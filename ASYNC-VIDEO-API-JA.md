# 動画生成APIの非同期処理：task_id・ポーリング・タイムアウトの実装ガイド

動画生成は、一般的なテキストAPIのようにリクエストを送ればすぐに完成するとは限りません。
APIに生成を依頼する処理と、生成が完了した映像を取得する処理を分離すると、
待ち時間や一時的な障害があっても、同じ動画を二重に生成する事故を防ぎやすくなります。

本記事は VelyxCloud の運営チームによる実装例です。
公開されている [APIドキュメント](https://velyxcloud.com/docs?lang=ja&ref=github_ja_async_api&utm_source=github&utm_medium=referral&utm_campaign=ja_async_video_api) と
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
POST は含まれておらず、新しい動画を生成しません。30秒間隔、最大10回、約5分の確認枠は
公開 n8n テンプレートの方針を参考にした**クライアント側の例**で、
APIの完了保証やプラットフォームの許容頻度を示すものではありません。
ソケットのタイムアウトは厳密な総経過時間の保証ではありません。

```python
import json
import os
import re
import sys
import time
from urllib.error import HTTPError, URLError
from urllib.parse import urlsplit
from urllib.request import HTTPRedirectHandler, Request, build_opener

class NoRedirect(HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        # 認証付きのリクエストを別のURLに転送しない。
        raise HTTPError(req.full_url, code, msg, headers, fp)

def poll(task_id, api_key, *, interval=30, deadline_seconds=300,
         max_checks=10):
    # この例では vid_ + 10桁の16進数のIDを受け付ける。
    if not isinstance(task_id, str) or not re.fullmatch(
            r"vid_[0-9a-f]{10}", task_id):
        return {"result": "invalid_task_id"}
    url = "https://api.velyxcloud.com/v1/videos/generations/" + task_id
    opener = build_opener(NoRedirect())
    deadline = time.monotonic() + deadline_seconds
    for check in range(max_checks):
        remaining = deadline - time.monotonic()
        if remaining <= 0:
            break
        try:
            req = Request(url, headers={"Accept": "application/json"})
            req.add_unredirected_header("Authorization", f"Bearer {api_key}")
            with opener.open(req, timeout=min(15, remaining)) as resp:
                data = json.load(resp)
        except HTTPError as exc:
            # リダイレクトや429/503も含め、その時点で確認を止める。
            return {"result": "http_error", "http_status": exc.code,
                    "retry_after": exc.headers.get("Retry-After")}
        except (URLError, TimeoutError, ValueError):
            return {"result": "check_interrupted"}
        if not isinstance(data, dict) or data.get("task_id") != task_id:
            return {"result": "invalid_response"}
        status = data.get("status")
        if status == "succeeded":
            video_url = data.get("video_url")
            if not isinstance(video_url, str):
                return {"result": "missing_video_url"}
            try:
                parsed = urlsplit(video_url)
                if (parsed.scheme != "https" or not parsed.hostname
                        or parsed.username or parsed.password
                        or any(c.isspace() for c in video_url)):
                    return {"result": "invalid_response"}
            except ValueError:
                return {"result": "invalid_response"}
            return {"result": "succeeded", "video_url": video_url}
        if status == "failed":
            return {"result": "failed"}
        if status not in ("queued", "processing", "syncing_r2"):
            return {"result": "invalid_response"}
        remaining = deadline - time.monotonic()
        if remaining <= 0 or check + 1 >= max_checks:
            break
        time.sleep(min(interval, remaining))
    return {"result": "poll_timeout"}

if __name__ == "__main__":
    result = poll(sys.argv[1], os.environ["VELYX_API_KEY"])
    # 動画URLやAPIキーを不用意にログへ出さない。
    print(result["result"])
```

利用例：上のコードを `poll_video.py` として保存し、
`python3 poll_video.py "<実際のtask_id>"` を実行します。
この例のID形式は入力を限定するためのものです。形式が異なる場合は、最新の仕様を確認してから変更してください。
不正なID、別のジョブの応答、未知の状態、HTTPリダイレクトは確認を停止します。
戻り値では成功時にURLを取得できますが、実行例では結果の状態だけを表示します。
このGET例は、ネットワーク接続を行わない11項目のテスト（成功・失敗・上限・不正入力・HTTPエラーなど）で確認しました。実際のAPI接続や動画生成は未検証です。
アプリでは生成されたURLを必要な権限で扱い、ログに不用意に残さないでください。

## 3. タイムアウトを生成失敗と混同しない

| 状態・エラー | アプリ側の処理 |
| --- | --- |
| HTTP 202 / queued | task_id を保存し、後から同じジョブを確認 |
| succeeded | video_url を確認し、必要に応じて映像を検品 |
| failed | 失敗として記録し、原因やクレジット処理を確認してから再生成の要否を判断 |
| poll_timeout / check_interrupted / invalid_response / invalid_task_id / missing_video_url | 状態確認が止まっただけ。task_id を保持し、後から確認。再生成しない |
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
[公開 n8n テンプレート](https://velyxcloud.com/n8n-ai-video-workflow?ref=github_ja_async_api&utm_source=github&utm_medium=referral&utm_campaign=ja_async_video_api) を参照してください。
このテンプレートは5秒のテキストからの動画生成、30秒待機、状態分岐を構成済みです。
本番業務への組み込み前に、必要なエラー処理・検品・上限を整備してください。

[公式APIドキュメント](https://velyxcloud.com/docs?lang=ja&ref=github_ja_async_api&utm_source=github&utm_medium=referral&utm_campaign=ja_async_video_api) ·
[VelyxCloud 開発者向けサイト](https://velyxcloud.com/?ref=github_ja_async_api&utm_source=github&utm_medium=referral&utm_campaign=ja_async_video_api)
