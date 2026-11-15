# BE 개발 요청서 — IMP-2 시크릿 매칭 (FE 연동)

> **작성**: 2026-11-16 · FE 담당: @junseo2323
> **대상**: `ditto-develop/ditto-server`
> **근거**: 서버 #378 · #380 (머지) · #382 (리뷰 중), ADR 0053 · 0054, 운영 Swagger(`https://api.ditto.pics/v3/api-docs`) 2026-11-16 대조
> **기획**: IMP-2 시크릿 매칭 기획서 (내부명 패자부활전 — 유저 화면에는 '시크릿 매칭'만 씁니다)
> **관련**: [BE 개발 요청서](BE-Request) · FE 브랜치 `feat/s3-migration`
> **요청 4건 + 확인 6건 · [개발] × 1 + [확장] × 3 · P1**

---

## 요약

| # | 항목 | 태그 | 우선 | FE 현재 상태 |
|---|---|---|---|---|
| 1 | 시크릿 매칭 홈 상태 (`GET /api/v1/matching/secret-status`) | 개발 | **P1** | 화면 완성 · `SECRET_MATCHING` 플래그 뒤 · 목업으로만 동작 |
| 2 | 1:1 후보 응답에 `candidateOrigin` | 확장 | **P1** | 결과 화면 머리글이 이 값으로 바뀝니다 · 없으면 정규 화면 |
| 3 | 알림 — 시크릿 매칭 **성사(서로 수락)** 알림 · 목요일 `NO_MATCH` 문구에 안내 합치기 | 확장 | **P1** | 알림 센터는 모르는 type 도 기본 아이콘으로 뜹니다 |
| 4 | 늦게 완주한 회원의 기록 통계 (겹친 사람 · 소수 의견이 0 으로 나옴) | 확장 | **P1** | 비율 기준 표기는 FE 가 이미 붙였습니다(모든 회원). 0 으로 나오는 두 칸만 남았습니다 |

**FE 는 1·2번 계약대로 이미 만들어 두었습니다.** 단 1번 API 는 운영에 뜨기 전까지 **부르지 않게 막아 두었고**
(테스터 기기가 없는 경로를 부르지 않도록), 뜨면 FE 가 스위치 한 줄(`SECRET_MATCHING_STATUS_API_LIVE`)을 켜 배포합니다. 화면은 서버 플래그 `SECRET_MATCHING` 이 켜지거나 테스터 모드(홈 로고
7번)인 기기에서만 보입니다. 서버에서 플래그를 켜는 순간 FE 도 같이 열리므로 **FE 별도 배포 없이 같은 날 공개**됩니다.
경로·필드 이름은 편하신 대로 바꾸셔도 됩니다 — 회신 주시면 FE 는 상수 하나와 타입 하나만 고칩니다.

---

## 0. 지금 운영 BE 로는 왜 안 되나

| 화면 | 필요한 값 | 운영 BE |
|---|---|---|
| 홈 카드 4상태 (기회 있음 / 기다리는 중 / 자동 참여 / 종료) | 이 회원이 지금 어느 상태인지 + 다음 라운드 시각 | 없음. FE 가 기간·후보·진행으로 추측하면 KST 경계(목 00:00 · 금 00:00 · 토 20:00)를 기기 시계로 판단하게 됩니다 |
| 홈 [퀴즈 풀어보기] → 1:1 퀴즈 | 이번 주 1:1 퀴즈셋 ID | **목~일에 못 얻습니다.** `quiz-sets/current-week` 는 빈 목록, `quiz-progress/current` 는 시작 전입니다(ADR 0053) |
| 결과 화면 "시크릿 매칭 결과" 머리글 | 후보가 어느 라운드에서 왔는지 | `match_candidate.candidate_origin` 은 생겼지만(#382) 응답에 없습니다 |
| 성사 알림 | 시크릿 성사 시 "바로 대화하세요" | `MATCH_ACCEPTED` 본문이 "금요일에 설레는 만남이 시작돼요!" 로 고정입니다 — 금·토 성사에는 틀립니다 |

---

## 1. [개발] 시크릿 매칭 홈 상태 — `GET /api/v1/matching/secret-status` (P1)

로그인 회원 기준, 서버 시각(KST)으로 판정해 주세요.

```jsonc
// GET /api/v1/matching/secret-status
{
  "state": "TARGET",                         // 아래 표
  "quizSetId": 123,                          // 이번 주 활성 1:1 퀴즈셋. TARGET 이면 필수, 나머지는 null 이어도 됩니다
  "nextRoundAt": "2026-11-20T20:00:00+09:00" // 다음 라운드 시각. 마지막 라운드(토 20:00)가 지났으면 null
}
```

| state | 언제 (제안 — 판정은 서버 재량) | FE 홈 카드 |
|---|---|---|
| `NONE` | 플래그 꺼짐 · 월~수 · 목요일 **정규 후보가 있는** 정시 완주자 · 그룹 성사자 등 시크릿 매칭과 무관할 때 | **지금 화면 그대로** |
| `TARGET` | 목 00:00 ~ 토 19:59, 이번 주 1:1 셋을 아직 완주 안 했고 풀 수 있는 회원(목~토 가입 · 월~수 미참여 · 그룹 미성사 금 00:00~) | "시크릿 매칭 기회가 있어요" + [퀴즈 풀어보기] → `quizSetId` 로 바로 1:1 퀴즈 |
| `WAITING` | 늦게 완주했고 다음 라운드 전, 시크릿 후보 아직 없음 | "시크릿 매칭을 기다리고 있어요 · {금/토}요일 저녁 8시에 결과가 나와요" |
| `AUTO_JOINED` | 1:1 미매칭(후보 0명 · 수락 없음)이고 다음 라운드에 자동으로 들어감 | "이번엔 인연이 닿지 않았지만 {금/토}요일 저녁 8시 시크릿 매칭에 자동으로 참여해요" (버튼 없음) |
| `CANDIDATES` | 시크릿 라운드 후보(`SECRET_*`)가 1명 이상 있고 아직 미성사 | 기존 1:1 후보 카드 → 결과 화면 |
| `MATCHED` | 이번 주 1:1 성사(정규·시크릿 무관) | 기존 대화 카드 |
| `CLOSED` | 토 20:00 이후, 미성사이고 남은 시크릿 후보도 없음 | "이번 주 매칭은 모두 끝났어요" + [지난 퀴즈 풀어보기] → 기록 탭 |

- **목요일 정규 후보가 있는 사람은 목요일에는 `NONE`** 으로 주세요. `AUTO_JOINED` 로 주면 FE 가 목요일 정규 결과 카드 대신
  자동 참여 카드를 그립니다. 금 00:00 부터는 미성사면 `AUTO_JOINED` 이 맞습니다(기획: "1:1 미매칭 = 라운드 시각에 아직 성사 안 된 사람").
- `CANDIDATES` 는 `CLOSED` 보다 앞서 주세요. 토 20:00 라운드가 후보를 줬으면 일요일까지 신청·수락할 수 있어야 합니다.
- `nextRoundAt` 은 요일 문구("금요일"/"토요일")에만 씁니다. FE 는 기기 시계로 요일을 계산하지 않습니다. 금 20:00 이 지나면
  토 20:00 을 주세요.
- 플래그가 꺼져 있으면 `NONE` 200 이면 됩니다. FE 는 플래그가 꺼진 기기에서는 이 API 를 부르지 않고, 실패도 `NONE` 으로 봅니다.

---

## 2. [확장] 1:1 후보에 `candidateOrigin` — `GET /api/v1/matches/1on1` (P1)

```jsonc
"candidates": [
  { "userId": 501, "nickname": "수민", /* …지금 필드 그대로… */ "candidateOrigin": "SECRET_FIRST" }
]
```

- 값은 #382 의 `match_candidate.candidate_origin` 그대로(`REGULAR` · `SECRET_FIRST` · `SECRET_SECOND`)면 됩니다.
- FE 는 `SECRET_*` 후보가 하나라도 있으면 결과 화면을 "시크릿 매칭 결과" 머리글 + "서로 선택하면 바로 대화가 열려요 · 일요일 밤까지"
  안내로 바꿉니다. 목요일 정규 후보도 같은 목록에 그대로 보여 줍니다(기획: 목요일 후보 유지).
- 그룹 후보(`/matches/group`)에는 필요 없습니다.

---

## 3. [확장] 알림 (P1)

기획 결정(2026-11-16): **시크릿 매칭 알림은 성사(서로 수락)했을 때만** 보냅니다. 라운드가 후보를 만들었을 때는 보내지 않습니다
(#382 의 "정규 결과 알림은 정규 후보만"과 같은 방향입니다).

| # | 요청 | 지금 |
|---|---|---|
| (a) | 시크릿 후보 쌍이 서로 수락해 성사되면 알림. 딥링크는 그 1:1 **채팅방**(`/chat/one-on-one/{roomId}`). 새 type 이든 기존 type 의 문구 분기든 편하신 쪽으로 | 수락 알림 `MATCH_ACCEPTED` 의 본문이 "금요일에 설레는 만남이 시작돼요!" 고정, 딥링크는 매칭 화면 |
| (b) | 금~일(대화 기간)에 성사된 정규 1:1 도 (a) 와 같은 "바로 대화" 문구가 맞습니다. 방이 바로 열리기 때문입니다 | 같음 |
| (c) | 목요일 `NO_MATCH` 에 시크릿 매칭 안내를 합쳐 주세요(플래그 켜졌을 때만). 예) 본문 "금요일 저녁 8시 시크릿 매칭에 자동으로 참여해요." | "이번 주는 답이 닿지 않았어요 / 다음 주에 새로운 질문으로 다시 찾아볼게요." |

- 새 type 을 만드시면 type 이름만 알려 주세요. FE 알림 센터는 표에 없는 type 도 기본 아이콘으로 띄우고, 이동은 `deepLink` 만 봅니다.
- 푸시를 눌러 채팅방으로 들어온 경우 FE 는 뒤로가기를 홈으로 보냅니다(앱 웹뷰 "연결할 수 없어요" 화면 대응). 서버 쪽 작업은 없습니다.

---

## 4. [확장] 늦게 완주한 회원의 기록 통계 (P1)

늦게 완주한 회원(`completed_at > end_date`)은 마감 스냅샷에 들지 않아(#377·ADR 0053) `quiz_member_stat` 행이 없습니다. 그래서
`GET /api/v1/quiz-history/{quizSetId}` 가 지금 이렇게 나옵니다 (`QuizHistoryService` 112~118행):

| 필드 | 늦게 완주한 회원에게 | 문제 |
|---|---|---|
| `choices[].percent` · `minority` | 스냅샷(월~수 완주자) 값 | 맞습니다. 누구 기준인지는 FE 가 적었습니다: 기록 상세 "선택 비율은 퀴즈 참여자 N명 기준이에요"(N = `participantCount`, 모든 회원) |
| `participantCount` | 스냅샷 참여자 수(월~수) | 본인이 빠진 숫자입니다. 위 표기로 해결 |
| `result.overlapCount` | **항상 0** | "나와 8개 이상 답이 겹친 사람 0명" — 실제로는 있을 수 있습니다 |
| `result.minorityCount` | **항상 0** | 문항마다 `minority: true` 가 붙어도 머리 카드는 "나만의 소수 의견 0개" 로 어긋납니다 |
| 목록 `weeks[].minorityCount` · 요약 `minorityCount` | 0 으로 합산 | 같음 |

요청:

1. 늦게 완주한 회원도 **스냅샷에 대조해** `overlapCount` · `minorityCount` 를 계산해 주세요(스냅샷 숫자는 바꾸지 않고, 그 회원 몫만
   조회 때 계산하거나 따로 저장). 기획: "통계 스냅샷은 다시 만들지 않기. 늦게 푼 답은 스냅샷에 대조만 하기".
2. ~~상세 응답에 `completedLate`~~ — **필요 없어졌습니다**(2026-11-16 기획 결정: 기준 표기는 모든 회원에게 붙입니다).
3. 대화방 "우리의 답변"(`quiz-compare` · `quiz-distribution`)도 같은 스냅샷이라 FE 문구를 "전체의 n%" → "퀴즈 참여자의 n%" 로
   바꿨습니다. 서버 작업은 없고 확인만 부탁드립니다(확인 (5)).

---

## 5. [확인] 정해 주셔야 하는 것

| # | 질문 | FE 가 임시로 둔 값 |
|---|---|---|
| (1) | 1번 API 경로·이름 | `GET /api/v1/matching/secret-status` |
| (2) | 그룹 주에 1:1 도 늦게 푼 회원(그룹 미성사 → 금요일 1:1) 에게 `/matches/group` · `/matches/1on1` 둘 다 200 인지 | 둘 다 200 이라고 보고, 시크릿 상태가 `CANDIDATES`·`MATCHED` 면 1:1 쪽을 그립니다 |
| (3) | 시크릿 성사 시 대화방이 **즉시** 열리고 월 00:00 에 끝나는지(기존 규칙) | 그렇게 봅니다. 홈 수락 토스트도 대화 기간이면 "지금 바로 대화를 시작해 보세요" 로 바꿨습니다 |
| (4) | 토 20:00 이후 1:1 셋 제출·조회의 4007 외에, 늦은 구간에 FE 가 받을 수 있는 다른 코드 | 4007 만 처리합니다(제출: 토스트 후 홈, 진입: 안내 모달 후 홈). 그룹 셋은 늦은 진입 경로가 없습니다 |
| (5) | `quiz-compare` · `quiz-distribution` 의 `percent` 가 마감 스냅샷(월~수 완주자) 기준인지 | 그렇다고 보고 같은 표기를 붙입니다 |
| (6) | 늦게 완주한 회원의 기록 상세 `phase` 가 완주 직후 바로 `CLOSED`(결과 공개)인지 — 공개 시각(목 00:00)이 이미 지났으므로 | 그렇다고 봅니다 |

---

## 6. 회신 체크리스트

- [ ] 1번 API 를 이 모양으로 만들 수 있습니까? 바꾸실 경로·필드·state 가 있으면 적어 주세요.
- [ ] 목요일 정규 후보 보유자를 `NONE` 으로, `CANDIDATES` 를 `CLOSED` 보다 앞서 주실 수 있습니까?
- [ ] 2번 `candidateOrigin` 을 1:1 후보 응답에 실어 주실 수 있습니까?
- [ ] 3번 (a)~(c) — 성사 알림 type 이름과 문구
- [ ] 4번 — 늦은 완주자 `overlapCount`·`minorityCount` 대조 계산
- [ ] 확인 (1)~(6) 답
- [ ] `SECRET_MATCHING` 을 켤 날짜. FE 는 서버 플래그를 따라 같이 열리므로 FE 배포는 필요 없습니다

---

## 부록. FE 쪽 위치 (참고용)

| 무엇 | 파일 |
|---|---|
| 홈 상태 계약 타입 · 요일 판정 | `src/features/matching/model/secretMatching.ts` |
| 호출부 (경로 상수) | `src/features/matching/api/secretMatchingApi.ts` |
| `candidateOrigin` | `src/features/matching/api/matchingApi.ts` · `src/shared/lib/api/externalApi.ts` |
| 홈 분기 | `src/app/home/MainSection.tsx` · `src/components/home/SecretMatchingHome.tsx` · `src/components/home/_parts/SecretMatchingCard.tsx` |
| 늦은 응시 · 4007 | `src/app/quiz/current/page.tsx` (`?type=ONE_TO_ONE&quizSetId=`) · `src/shared/lib/api/apiError.ts` |
| 결과 화면 머리글 | `src/features/matching/containers/MatchingResultContainer.tsx` |
| 플래그 | `src/shared/lib/featureFlags.ts` → `"SECRET_MATCHING"` |
| 목업 | `src/mocks/handlers.ts` · `src/mocks/fixtures/secret-matching-status.json` |
| E2E | `cypress/e2e/days/secret-matching.cy.ts` |
