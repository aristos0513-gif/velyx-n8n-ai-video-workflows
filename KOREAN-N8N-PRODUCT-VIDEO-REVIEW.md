# n8n으로 5초 상품 B-roll 만들기: 쇼핑몰·광고팀의 실패 처리와 검수 흐름

쇼핑몰 운영팀에서 상품별 숏폼 소재를 만들 때 중요한 것은 생성량만이 아닙니다.
잘못된 상품 이미지가 광고에 노출되거나, 실패한 작업을 반복 실행해 비용이 늘어나는 상황을 먼저 막아야 합니다.

한국 국가데이터처의 [2026년 9월 온라인쇼핑 동향](https://www.mods.go.kr/boardDownload.es?bid=241&list_no=447781&seq=1#page=7)에 따르면 온라인쇼핑 거래액 중 모바일 비중은 76.4%였습니다.
모바일 고객을 위한 세로 영상 제작을 검토할 만한 배경이지만, 이 수치가 AI 영상의 광고 효과를 의미하지는 않습니다.

이 글은 VelyxCloud 운영팀이 작성한 실무 가이드입니다.
[공개 n8n 템플릿](./velyx-ai-video-generator.json)과 [API 문서](https://velyxcloud.com/docs?lang=ko&ref=github_ko_product_review&utm_source=github&utm_medium=referral&utm_campaign=ko_product_video_review)를 바탕으로,
실제 상품 촬영본을 보완하는 생성형 B-roll(보조 영상)을 한 개씩 제작하고 검수하는 방식을 제안합니다.
예시는 실제 영상 렌더링이나 광고 성과를 검증한 결과가 아니며, 쇼핑몰·광고 플랫폼에 자동 게시하는 기능도 포함하지 않습니다.

## 1. 영상의 역할부터 정하기

| 영상 역할 | 예시 | 주의할 점 |
| --- | --- | --- |
| 캠페인 분위기 | 빛이 들어오는 테이블, 천의 질감, 스튜디오 배경 | 실제 판매 상품이라고 표현하지 않기 |
| 컷 사이 연결 화면 | 깨끗한 배경 위의 느린 카메라 이동 | 로고·문구가 임의로 생기지 않았는지 확인 |
| 실제 상품 소개 | 제품 패키지, 색상, 크기, 기능 | 실제 촬영본이나 별도 검증한 이미지 기반 제작 방식 사용 |

가령 스킨케어 브랜드의 상세 페이지에 쓰일 영상이라면, 실물과 다른 병에 상표를 붙인 영상을 생성하는 대신
제품 촬영본 앞뒤에 들어갈 빛과 수면의 움직임 같은 분위기 컷을 테스트할 수 있습니다.
효능, 전후 비교, 사용 결과를 보여 주는 영상으로 오인되지 않도록 실제 자료와 구분합니다.

### 첫 번째 9:16 테스트
다음 영어 프롬프트는 시작점일 뿐이며, 특정 모델의 결과가 보장되는 것은 아닙니다.

```text
Soft daylight moving across a clean ivory studio background,
subtle water reflections on the wall, gentle slow camera movement,
one continuous shot, no products, no logos, no lettering.
```

실제 제품의 외관을 재현하려는 목적이 아니라, 편집에서 사용할 배경 컷입니다.
자사 실제 제품 클립과 결합할 때 감독자나 브랜드 담당자가 최종 문맥을 확인하세요.

## 2. 기존 n8n 템플릿에서 한 건 실행하기

1. [워크플로 JSON](./velyx-ai-video-generator.json)을 가져오고,
   `Create Video (Velyx)`와 `Check Status (Velyx)` 두 HTTP Request 노드에 본인의 Header Auth 자격 증명을 지정합니다.
   인증 키를 코드 또는 공유 문서에 적지 않습니다.
2. `Video Prompt Form`에 Prompt, Model, Aspect Ratio를 입력합니다.
   위 예시는 `9:16`을 선택하며, 현재 템플릿의 생성 시간은 5초로 고정돼 있습니다.
   최신 모델 및 크레딧 조건은 [API 문서](https://velyxcloud.com/docs?lang=ko&ref=github_ko_product_review&utm_source=github&utm_medium=referral&utm_campaign=ko_product_video_review)와 계정에서 확인합니다.
3. 예산이 확인된 경우에만 한 건 실행합니다. 생성 요청은 크레딧을 사용할 수 있으므로 최초부터 대량 실행하지 않습니다.
4. `Wait 30s` 이후 `Check Status (Velyx)`가 동일한 `task_id`를 조회하고,
   `Route by Status`에서 Succeeded, Failed, Timeout 또는 Processing으로 분기합니다.

현재 템플릿의 폼에는 상품 참조 이미지 입력란이 없습니다.
이미지 기반 제작이나 쇼핑몰 상품 목록 연동, 게시 자동화는 별도로 설계하고 검증해야 합니다.

## 3. 작업 상태와 검수 상태를 별도로 관리하기

영상 생성이 성공했다고 바로 광고 소재가 승인된 것은 아닙니다.
스프레드시트 또는 내부 데이터베이스에 다음과 같이 한 소재 버전당 한 행을 기록하는 것을 권장합니다.

```csv
asset_id,version,aspect_ratio,task_id,render_state,video_url,requested_model,executed_model,charged_credits,refunded_diff_credits,review_state,reviewer,rights_ok,product_accuracy_ok,published
campaign-001,1,9:16,vid_example,succeeded,https://example.invalid/sample.mp4,example-requested-model,example-executed-model,,,pending,,false,false,false
```

위 한 행은 가상의 데이터입니다. 빈 비용 필드는 미확인 상태이며 0으로 계산하지 않습니다.
`render_state`와 `review_state`는 운영팀이 관리하도록 제안하는 필드입니다.
기존 템플릿의 성공 분기에서 `Format Video Output`은 `video_url`, `task_id`,
`requested_model`, `executed_model`, `charged_credits`, `refunded_diff_credits`를 반환하도록 구성돼 있습니다.
스프레드시트에 저장하기 전에 각 값이 실제 응답에 있는지 확인하세요.

### 검수 후에만 다음 단계로

아래는 n8n의 IF 노드 또는 사내 검수 시스템에서 구현할 수 있는 판정 원칙입니다.
원본 템플릿에 이미 포함된 노드가 아니며, 실제 게시를 수행하는 설정도 아닙니다.

```python
def ready_for_human_release(row):
    return (
        row.get("render_state") == "succeeded"
        and isinstance(row.get("task_id"), str)
        and bool(row["task_id"].strip())
        and isinstance(row.get("video_url"), str)
        and row["video_url"].startswith("https://")
        and row.get("review_state") == "approved"
        and isinstance(row.get("reviewer"), str)
        and bool(row["reviewer"].strip())
        and row.get("rights_ok") is True
        and row.get("product_accuracy_ok") is True
        and row.get("published") is False
    )
```

이 예시는 모든 조건이 맞을 때만 사람이 게시할 수 있는 대기열로 넘기는 간단한 필터입니다.
CSV의 true/false는 문자열로 들어올 수 있으므로, 필터를 적용하기 전에 신뢰할 수 있는 내부 스키마에서 불리언 값으로 변환합니다. 누락되거나 형식이 잘못된 값은 승인으로 처리하지 않습니다.
URL의 유효성·접근 권한·영상 품질은 별도로 확인합니다.
검수 담당자는 승인된 사용자여야 하며, 데이터의 쓰기 권한은 내부에서 통제해야 합니다.
동시에 두 번 게시되는 것을 막으려면 실제 시스템에서 고유한 소재 버전 ID, 게시 기록, 동시성 제어를 추가합니다.
승인되지 않은 상태를 자동으로 통과시키거나 게시 계정의 제한을 우회하지 않습니다.

## 4. 실패·타임아웃을 운영 기록으로 남기기

| 상황 | 조치 |
| --- | --- |
| Succeeded | URL 및 실제 비용을 확인 후 검수 대기열로 이동 |
| Failed | 실패 원인을 확인. 기존 요청의 처리 상태와 크레딧을 확인하기 전 자동 재생성 금지 |
| Timeout | 조회 시간 한도에 도달한 것. 기존 task_id를 보존하고 나중에 같은 작업을 확인 |
| HTTP 429 | 동시 실행 제한 또는 레이트 제한. 신규 작업을 멈추고 공식 안내 또는 Retry-After에 따른 대기 |
| HTTP 401/403/451 | 인증·계정·지원 지역 상태를 확인하고 해당 작업 중단 |
| HTTP 402/503 | 잔액 또는 서비스 상태 확인. 자동 결제나 연속 재시도 금지 |

원본 워크플로의 상태 분기와 HTTP 요청 자체의 오류는 구분해야 합니다.
운영 환경에서는 [n8n 공식 오류 처리 안내](https://docs.n8n.io/flow-logic/error-handling/)에 따라
별도 Error Workflow를 설정하여 실패 실행을 기록하고, 필요한 경우 담당자가 직접 조사하도록 구성할 수 있습니다.
HTTP Request가 중단된 경우 생성 여부를 확인하기 전 전체 실행을 다시 시작하지 않습니다.

## 5. 소재 제작 비용은 승인된 결과를 기준으로 측정하기

첫 주에는 테스트 건수, 생성 성공 건수, 검수 통과 건수, 실제 사용 크레딧과 검수 시간을 별도로 기록합니다.
예를 들어 **승인된 소재 한 개당 실제 사용 크레딧**을 보면,
단순한 생성 성공률보다 제작 방식 선택에 도움이 됩니다. 모든 작업의 확정 비용을 같은 기간으로 합산한 뒤
승인 소재 수로 나눕니다. 승인 결과가 0건이거나 비용 데이터가 누락되면 해당 지표는 미확인으로 남깁니다.
크레딧 차액 환불을 중복 차감하지 말고, 공식 결제 기록에 확정된 실제 비용을 사용합니다.
광고 클릭률·구매 전환은 소재 제작 지표와 별도 실험으로 측정합니다.

다른 비율의 예시는 [영문 B-roll 프롬프트 가이드](./PRODUCT-VIDEO-RECIPES.md),
실패와 인증 관련 자세한 설명은 [트러블슈팅 가이드](./TROUBLESHOOTING.md)를 참고하세요.

[Velyx의 n8n 워크플로 안내](https://velyxcloud.com/n8n-ai-video-workflow?ref=github_ko_product_review&utm_source=github&utm_medium=referral&utm_campaign=ko_product_video_review) ·
[API 문서](https://velyxcloud.com/docs?lang=ko&ref=github_ko_product_review&utm_source=github&utm_medium=referral&utm_campaign=ko_product_video_review) ·
[VelyxCloud 둘러보기](https://velyxcloud.com/?ref=github_ko_product_review&utm_source=github&utm_medium=referral&utm_campaign=ko_product_video_review)
