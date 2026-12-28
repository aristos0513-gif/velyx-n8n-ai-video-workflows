# 動画生成APIの非同期処理：task_id・ポーリング・タイムアウトの実装ガイド

動画生成は、一般的なテキストAPIのようにリクエストを送ればすぐに完成するとは限りません。
APIに生成を依頼する処理と、生成が完了した映像を取得する処理を分離すると、
待ち時間や一時的な障害があっても、同じ動画を二重に生成する事故を防ぎやすくなります。

本記事は VelyxCloud の運営チームによる実装例です。
公開されている [APIドキュメント](https://velyxcloud.com/docs?lang=ja&ref=github_ja_async_api&utm_source=github&utm_medium=organic&utm_campaign=ja_async_video_api) と
[n8nワークフロー](velyx-ai-video-generator.json) の契約に基づきます。
サンプルは実際に動画を生成して検証したものではありません。APIを呼び出す場合は、
利用可能地域・残高・モデルの現在の条件を確認してください。

## 1. 作成は一回だけ、結果取得は別にする

公式ドキュメントによると、以下のエンドポイントは非同期ジョブを受理し、HTTP 202 と
`task_id` を返します。`202` は「動画の完成」ではなく「処理の受理」です。

```bash
# VELYX_API_KEY は事前に安全な環境変数に設定してください。
# この POST は生成を依頼するため、クレジットが必要です。
# 実行する前にモデルと費用を確認し、同じ注文で繰り返し実行しないでください。
curl --fail-with-body --max-time 30 --request POST \
  https://api.velyxcloud.com/v1/videos/generations \
  --header "Authorization: Bearer ${VELYX_API_KEY:?API key is not set}" \
  --header "Content-Type: application/json" \
  --data '{"model":"kling-4.0-flash","prompt":"A ceramic mug beside a window, gentle morning light, slow camera push-in","duration":5,"aspect_ratio":"16:9"}'
```

受理時の応答例（説明用の架空ID、実際の生成結果ではありません）：

```json
{"task_id":"vid_example","status":"queued"}
```

自分のサービス側では、社内のジョブIDと返された `task_id` を関連付け、永続化します。
送信後に通信が途切れた場合は、サーバーがジョブを受理した可能性があります。
同じ POST を自動再送しないでください。受理の有無を既存の記録やサポートで確認します。
この例は API の冪等キーや自動重複排除を前提としていません。

## 2. 取得は同じ task_id で行う

既存のジョブの状態を読み出すための Python 3 の最小例です。
POST は含まれておらず、新しい動画を生成しません。30秒間隔、最大約5分は
公開 n8n テンプレートの方針を参考にした**クライアント側の例**で、
APIの完了保証やプラットフォームの許容頻度を示すものではありません。

```python
import json
import os
import sys
import time
from urllib.error import HTTPError, URLError
from urllib.parse import quote
from urllib.request import Request, urlopen

def poll(task_id, api_key, *, interval=30, deadline_seconds=300):
    url = (
        "https://api.velyxcloud.com/v1/videos/generations/"
        + quote(task_id, safe="")
    )
    deadline = time.monotonic() + deadline_seconds
    while time.monotonic() < deadline:
        remaining = deadline - time.monotonic()
        if remaining <= 0:
            break
        try:
            req = Request(url, headers={"Authorization": f"Bearer {api_key}"})
            with urlopen(req, timeout=min(15, remaining)) as resp:
                data = json.load(resp)
        except HTTPError as exc:
            # 429/503 なども含め、エラー時は連続リクエストを止める。
            # Retry-After が提示された場合はその指示を尊重する。
            return {"result": "http_error", "http_status": exc.code,
                    "retry_after": exc.headers.get("Retry-After")}
        except (URLError, TimeoutError, ValueError):
            return {"result": "check_interrupted"}
        if not isinstance(data, dict) or not isinstance(data.get("status"), str):
            return {"result": "invalid_response"}
        status = data["status"]
        if status == "succeeded":
            if not data.get("video_url"):
                return {"result": "missing_video_url"}
            return {"result": "succeeded", "video_url": data["video_url"]}
        if status == "failed":
            return {"result": "failed"}
        # queued 等の非終端状態では、同じジョブのみを再確認する。
        remaining = deadline - time.monotonic()
        if remaining <= 0:
            break
        time.sleep(min(interval, remaining))
    return {"result": "poll_timeout"}

if __name__ == "__main__":
    # 実際の task_id を引数として指定。キーは出力しない。
    result = poll(sys.argv[1], os.environ["VELYX_API_KEY"])
    print(result)
```

利用例：上のコードを `poll_video.py` として保存し、
`python3 poll_video.py "vid_example"` を実行します（vid_example は実際の task_id に置き換えてください）。
アプリでは生成されたURLを必要な権限で扱い、ログに不用意に残さないでください。

## 3. タイムアウトを生成失敗と混同しない

| 状態・エラー | アプリ側の処理 |
| --- | --- |
| HTTP 202 / queued | task_id を保存し、後から同じジョブを確認 |
| succeeded | video_url を確認し、必要に応じて映像を検品 |
| failed | 失敗として記録し、原因やクレジット処理を確認してから再生成の要否を判断 |
| poll_timeout / check_interrupted / invalid_response | 状態確認が止まっただけ。task_id を保持し、後から確認。再生成しない |
| 401 / 403 / 451 | 運用停止。認証・アカウント・利用可能地域を公式情報で確認。制限を回避しない |
| 402 | 残高を確認。自動課金や無条件の再試行をしない |
| 429 | 同時実行上限。新規ジョブを抑止し、稼働中ジョブの完了・Retry-After を待つ |
| 503 | メンテナンス。連続リクエストを止め、サービスの復旧状況を確認 |

タイムアウトはクライアント側の待ち時間の上限です。サーバー上の生成タスクが
終了・取消されたことを示すものではありません。

## 4. 本番実装のチェックリスト

- API キーはバックエンドのシークレットストアや環境変数に保管する。
- 自社ジョブIDと `task_id` を保存し、二重作成を防ぐ。
- 自社のジョブキューで同時実行数を制御する。
- ステータス取得の待ち時間と回数を制限し、エラー時に連続再試行しない。
- 成功後の映像品質・著作権・ブランド表現を確認してから配信する。
- 閲覧・登録・初回成功・課金を分けて計測する。動画生成と投稿の承認も分離する。

サーバーを自作せずに試したい場合は、
[公開 n8n テンプレート](https://velyxcloud.com/n8n-ai-video-workflow?ref=github_ja_async_api&utm_source=github&utm_medium=organic&utm_campaign=ja_async_video_api) を参照してください。
このテンプレートは5秒のテキストからの動画生成、30秒待機、状態分岐を構成済みです。
本番業務への組み込み前に、必要なエラー処理・検品・上限を整備してください。

[公式APIドキュメント](https://velyxcloud.com/docs?lang=ja&ref=github_ja_async_api&utm_source=github&utm_medium=organic&utm_campaign=ja_async_video_api) ·
[VelyxCloud 開発者向けサイト](https://velyxcloud.com/?ref=github_ja_async_api&utm_source=github&utm_medium=organic&utm_campaign=ja_async_video_api)
