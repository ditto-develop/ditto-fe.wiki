# BE 개발 요청서 — 8.1 퀴즈 기록 · 대화방 "우리의 답변"

> **작성**: 2026-11-03 · FE 담당: @junseo2323
> **대상**: `ditto-develop/ditto-server`
> **근거**: 운영 Swagger(`https://api.ditto.pics/v3/api-docs`) 2026-11-03 대조 · 서버 `main` 의 `QuizProgressService`
> **디자인**: Figma `8.1 기록` 섹션 [3240:35265](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3240-35265) — 8.1 기록 탭 · 8.1.1 1:1 대화방 · 8.1.2 그룹 대화방
> **관련**: [BE 개발 요청서](BE-Request) · FE 브랜치 `feat/s3-migration`
> **요청 4건 + 확인 6건 · [개발] × 3 + [확장] × 1 · P1~P2**

---

## 요약

| # | 항목 | 태그 | 우선 | FE 현재 상태 |
|---|---|---|---|---|
| 1 | 기록 탭 목록 + 요약 (`GET /quiz-records`) | 개발 | **P1** | 화면 완성 · **테스터 모드 뒤에 숨김** · MSW 목업으로만 동작 |
| 2 | 퀴즈셋 하나의 내 답 + 선택 비율 (`GET /quiz-records/{quizSetId}`) | 개발 | **P1** | 〃 |
| 3 | 대화방 멤버들의 문항별 답 (`GET /chat/rooms/{roomId}/quiz-answers`) | 개발 | **P1** | 〃 — 실패하면 대화방에서 조용히 숨깁니다 |
| 4 | 문항을 대화방에 올리기 (`POST /chat/rooms/{roomId}/quiz-shares` + `messageType: QUIZ`) | 개발 | P2 | 〃 |
| 5 | 문항에 "대화 힌트" 문구 2개(`topic`, `prompt`) — 어드민 입력 | 확장 | P2 | 목업 문구로 표시 중 |

**FE 는 이 계약대로 이미 만들어 두었습니다.** 화면은 **테스터 모드 뒤에 숨겨** 두었고(홈 로고 7번 누른 기기에서만 보임),
위 API 가 운영에 뜨면 테스터 기기에서 바로 확인한 뒤 공개합니다. 필드 이름·모양은 편하신 대로 바꾸셔도 되고, 회신 주시면 FE 가 맞춥니다.

---

## 0. 지금 운영 BE 로는 왜 안 되나

기록 화면이 쓰는 값 중 운영 BE 에 있는 건 사실상 없습니다.

| 화면 값 | 운영 BE | 비고 |
|---|---|---|
| 참여한 주 | `GET /users/me/stats` → `participationWeeks` | 이것 하나만 있습니다 |
| 답한 질문 · 소수 의견 수 | 없음 | |
| 지난 퀴즈 목록 | 없음 | |
| 지난 퀴즈의 내 답 | **막혀 있음** | `GET /quiz-progress/quiz-sets/{id}` 가 `validateActiveQuizSet` 으로 지난 퀴즈셋을 거절합니다. 이번 주 것도 목요일부터는 못 봅니다 |
| 제출 시각 ("10월 27일 21:14 제출") | 없음 | `QuizProgress` 가 완주 시 `updatedAt` 을 갖고 있으니 그 값이면 됩니다 |
| 선택지별 비율 · 소수 의견 판정 · "나와 8개 이상 겹친 사람" | 없음 | |
| 대화 상대의 문항별 답 | 없음 | `GET /users/{id}/answers` 는 `matchedCount`/`matchRate` 합계만 줍니다 |
| 문항 카드 메시지 | 없음 | `ChatMessageResponse.messageType` 이 `TEXT·IMAGE·SYSTEM` 뿐입니다 |

---

## 1. [개발] 기록 탭 — `GET /api/v1/quiz-records` (P1)

Figma [3254:37041](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3254-37041) — 상단 요약 3칸, "이번 주" 카드, "지난 퀴즈" 목록.

```jsonc
// GET /api/v1/quiz-records
{
  "summary": {
    "participatedWeeks": 3,     // 끝까지 푼 주의 수
    "answeredQuestions": 36,    // 끝까지 푼 퀴즈셋들의 답 수 합
    "minorityOpinions": 5       // 통계가 공개된 퀴즈셋에서 내 답이 소수 의견이었던 문항 수 합
  },
  "records": [                  // 내가 끝까지 푼(COMPLETED) 퀴즈셋, 최신 주 먼저
    {
      "quizSetId": 42,
      "year": 2026, "month": 10, "week": 4,   // /system/state 와 같은 키 — "4주차"
      "weekStartedOn": "2026-10-26",          // "10월 26일 주"
      "matchingType": "ONE_TO_ONE",           // ONE_TO_ONE | GROUP
      "title": "시간이 멈춘다면",
      "answeredCount": 12,
      "totalCount": 12,
      "submittedAt": "2026-10-27 21:14:00",   // 완주 시각
      "statsRevealAt": "2026-10-29 00:00:00", // 통계 공개 시각 (목요일 0시)
      "revealed": false,                      // 서버 시각 기준 statsRevealAt 경과 여부
      "isCurrentWeek": true,                  // 지금 운영 주의 퀴즈셋인지 → "이번 주" 카드
      "minorityCount": null                   // revealed 일 때만, 이 퀴즈셋의 소수 의견 문항 수
    }
  ]
}
```

- **완주하지 않은 퀴즈셋은 빼 주세요.** 진행 중(IN_PROGRESS) 카드는 디자인이 없습니다.
- 목록은 주 1건씩 쌓이므로(연 52건) **페이지네이션 없이** 시작해도 됩니다. 넣으시려면 알림 목록과 같은 `cursor` 방식이면 FE 가 맞춥니다.
- `revealed` 는 **서버가 판정**해 주세요. 기기 시계로 판정하면 시계가 틀린 기기에서 공개 전 통계를 요청하게 됩니다.

---

## 2. [개발] 퀴즈셋 상세 — `GET /api/v1/quiz-records/{quizSetId}` (P1)

한 응답으로 두 화면을 그립니다.

- 공개 전 "내 답변 보기" [3254:37938](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3254-37938) — 내 답 12개 + "통계 공개까지 10:49:25" + "지금까지 참여한 사람 50명+"
- 공개 후 "퀴즈 결과" [3255:37086](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3255-37086) — 선택지별 % 막대, "소수 의견" 칩, "나와 8개 이상 답이 겹친 사람 23명", "나만의 소수 의견 2개"

```jsonc
// GET /api/v1/quiz-records/{quizSetId}
{
  // 1번 records[] 항목의 필드 전부 +
  "participantCount": 312,       // 완주자 수 (공개 전에는 "지금까지" 값. FE 가 "50명+" 구간으로 표시)
  "similarMemberCount": 23,      // revealed 일 때만: 나와 similarThreshold 개 이상 같은 답을 고른 완주자 수
  "similarThreshold": 8,
  "questions": [
    {
      "quizId": 4203,
      "order": 3,
      "question": "시간이 멈춘다면 그 시각은?",
      "myChoiceId": 42032,
      "isMinority": true,        // revealed 일 때만
      "choices": [
        { "choiceId": 42031, "content": "오후 3시", "order": 1, "percent": 82 },   // percent: revealed 일 때만
        { "choiceId": 42032, "content": "새벽 2시", "order": 2, "percent": 18 }
      ]
    }
  ]
}
```

- **공개 전에는 `percent`·`isMinority`·`similarMemberCount` 를 null 로** 내려 주세요. 화면 문구가 "미리 보면 답이 흔들릴 수 있어서 퀴즈가 끝난 뒤에 보여드려요" 입니다. FE 가 안 그리는 것만으로는 응답에 값이 실려 나갑니다.
- `percent` 는 0~100 **정수, 문항 합 100** 으로 맞춰 주세요(반올림을 FE 가 하면 99·101 이 나옵니다).
- 내가 완주하지 않은 퀴즈셋이면 404(`0004`) 로 주시면 됩니다.
- 기존 `GET /quiz-progress/quiz-sets/{id}` 를 넓히는 대신 새 경로를 제안하는 이유: 그쪽은 **퀴즈 푸는 화면**용이라 활성 퀴즈셋 검증이 맞고, 기록은 지난 퀴즈셋을 읽어야 해서 검증이 반대입니다.

---

## 3. [개발] 대화방 "우리의 답변" — `GET /api/v1/chat/rooms/{roomId}/quiz-answers` (P1)

- 1:1 [3256:38411](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3256-38411) 진입 · [3257:52969](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3257-52969) 우리의 답변 — "같은 답 7 · 다른 답 5", 상대 닉네임과 문항별 답
- 그룹 [3270:34323](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3270-34323) 진입 · [3258:54028](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3258-54028) 우리 그룹의 답변 — "다 같은 답 4 · 반반 2", **누가 무엇을 골랐는지는 숨기고 인원 수만**
- 두 화면 모두 상단 "첫 대화 힌트" 카드: "두 분 모두 시간이 멈춘다면 **새벽 2시**를 골랐어요. 그 시간엔 주로 뭘 하세요?"

1:1·그룹이 **같은 응답 모양**을 쓰도록 했습니다. 같은 답/다른 답/반반 분류는 FE 가 합니다.

```jsonc
// GET /api/v1/chat/rooms/{roomId}/quiz-answers
{
  "roomId": 1,
  "quizSetId": 42,                 // 이 방을 만든 매칭의 퀴즈셋
  "title": "시간이 멈춘다면",
  "members": [                     // 나 포함, 방을 나간 사람 제외
    { "memberId": 1, "nickname": "새벽감성", "isMe": true },
    { "memberId": 2, "nickname": "사부작사부작", "isMe": false }
  ],
  "questions": [
    {
      "quizId": 4201,
      "order": 1,
      "question": "커튼을 열면 보이는 색은?",
      "prompt": "그 색을 보면 어떤 장면이 떠올라요?",   // 5번 — 없으면 null
      "myChoiceId": 42012,
      "sharedAt": null,            // 이 방에 이 문항을 올린 적이 있으면 그 시각 (4번)
      "choices": [
        {
          "choiceId": 42011, "content": "하늘빛", "order": 1,
          "memberCount": 1,        // 이 방 멤버 중 고른 사람 수
          "memberIds": [2],        // ★ 1:1 방에서만. 그룹은 null
          "percent": 58            // 통계 공개 후에만, 전체 완주자 기준
        },
        { "choiceId": 42012, "content": "노을빛", "order": 2, "memberCount": 1, "memberIds": [1], "percent": 42 }
      ]
    }
  ],
  "firstHint": {                   // 모두 같은 답을 고른 문항 중 전체에서 가장 적게 고른 답. 없으면 null
    "quizId": 4203,
    "topic": "시간이 멈춘다면",     // 5번
    "choiceContent": "새벽 2시",
    "prompt": "그 시간엔 주로 뭘 하세요?",
    "percent": 18                  // 공개 전이면 null — "새벽 2시는 전체의 18%만 고른 답이에요"
  }
}
```

- **그룹은 `memberIds` 를 반드시 null** 로 주세요. 디자인 문구가 "누가 어떤 답을 골랐는지는 보이지 않아요. 내 답만 표시돼요." 입니다. FE 가 안 그리는 것만으로는 응답에 실려 나갑니다.
- 그룹→1:1(재매칭) 방은 두 사람이라 1:1 과 같이 `memberIds` 를 주시면 됩니다. 원래 그룹 퀴즈셋 기준입니다.
- 퀴즈 매칭으로 생긴 방이 아니거나, 내가 그 방 멤버가 아니면 404/403.
- **FE 동작**: 이 API 가 실패하면 대화방의 요약 바·힌트·"우리의 답변" 진입점을 **조용히 숨깁니다.** 대화 자체는 영향이 없습니다.

---

## 4. [개발] 문항을 대화방에 올리기 — `POST /api/v1/chat/rooms/{roomId}/quiz-shares` (P2)

Figma [3279:35005](https://www.figma.com/design/WlvYAu5ONnUe7kVcDtmuqk/Ditto?node-id=3279-35005) — "이 질문으로 말 걸기"(1:1) / "대화방에 이 질문 올리기"(그룹) → 입력창 위에 문항 카드 미리보기 → "한마디 덧붙여 보세요 (선택)" → 전송.
디자인 메모: **텍스트 없어도 전송 가능**, **보낸 이력이 있는 문항은 버튼 비활성**.

```jsonc
// POST /api/v1/chat/rooms/{roomId}/quiz-shares
{ "quizId": 4201, "content": "여기선 답이 갈렸네요. 왜 하늘빛이에요?" }   // content 는 선택(빈 문자열 허용)

// 200 → 만들어진 채팅 메시지 (ChatMessageResponse + quiz)
{
  "id": 9001, "roomId": 1, "senderId": 1,
  "messageType": "QUIZ",          // ★ 신규
  "content": "여기선 답이 갈렸네요. 왜 하늘빛이에요?",
  "imageUrl": null, "unreadCount": 1, "createdAt": "2026-11-03 19:33:00",
  "quiz": {                       // ★ 신규 — 보낸 순간의 스냅샷
    "quizId": 4201, "order": 1, "question": "커튼을 열면 보이는 색은?",
    "prompt": "그 색을 보면 어떤 장면이 떠올라요?",   // 5번 — 그룹 카드 아래 힌트 질문 한 줄
    "choices": [
      { "choiceId": 42011, "content": "하늘빛", "memberCount": 1, "memberIds": [2] },   // 그룹은 memberIds null
      { "choiceId": 42012, "content": "노을빛", "memberCount": 1, "memberIds": [1] }
    ]
  }
}
```

- 투표 생성(`POST /votes` → SYSTEM 메시지)과 같은 방식입니다: **REST 로 만들고, 같은 메시지를 방 토픽(`/sub/chat/rooms/{roomId}`)으로도 뿌려 주세요.** FE 는 REST 응답을 바로 목록에 넣고, STOMP 로 같은 `id` 가 오면 중복을 거릅니다.
- `GET /chat/rooms/{roomId}/messages` 의 `QUIZ` 메시지에도 `quiz` 를 실어 주세요(다른 타입은 `quiz: null`).
- 카드에 `prompt` 까지 실어 주세요. 그룹 카드는 "질문 + 답 + 힌트 질문 한 줄"(Figma 주석 3273:38071)이라,
  메시지 하나만으로 카드를 그릴 수 있어야 3번을 따로 읽지 않은 화면(방 목록에서 바로 들어온 직후 등)에서도 같게 보입니다.
- `QUIZ` 를 새로 받는 곳들도 함께 봐 주세요: 방 목록 `lastMessage`, 채팅 푸시 본문(예: "{닉네임}님이 질문을 보냈어요"), 안읽음 수, 신고 증거 수집.
- 같은 문항을 같은 방에 **두 번 올리는 것을 막을지**는 확인 (3) 입니다.

---

## 5. [확장] 문항별 "대화 힌트" 문구 — 어드민 입력 (P2)

첫 대화 힌트와 문항 카드 아래 한 줄은 **사람이 쓴 문장**이라 서버가 생성할 수 없습니다.

| 필드 | 예 | 쓰이는 곳 |
|---|---|---|
| `topic` | "시간이 멈춘다면" | "두 분 모두 **{topic}** {답}을 골랐어요" — 문항을 문장 속에 넣는 짧은 주제 |
| `prompt` | "그 시간엔 주로 뭘 하세요?" | 힌트 카드 끝 질문 · "우리의 답변" 문항 카드의 힌트 한 줄 |

- `Quiz` 에 nullable 두 칸 + 어드민 퀴즈 폼에 입력란이면 충분합니다. 비어 있으면 FE 는 힌트 카드를 숨깁니다.
- 문구를 **선택지별로** 다르게 쓰고 싶으시면(같은 문항이라도 "새벽 2시" / "오후 3시" 에 다른 질문) 선택지에 두셔도 됩니다 — 확인 (5).

---

## 6. [확인] 정해 주셔야 하는 것

| # | 질문 | FE 가 임시로 둔 값 |
|---|---|---|
| (1) | **소수 의견** 판정 기준 | 목업은 "내 선택지 비율 < 25%". 시안의 18%·19% 는 소수, 34% 는 아님 |
| (2) | 통계 공개 시각 | 목요일 00:00 (시안 문구). 매칭 배치(목 05:00)와 같은 시각으로 둘지 |
| (3) | 같은 문항을 같은 방에 다시 올리기 | 1:1 은 시안대로 비활성. 그룹은 막지 않음 |
| (4) | **1:1 상대에게 문항별 답 공개** — 개인정보 처리방침상 문제 없는지 | 지금은 일치 개수·비율만 공개 중입니다 |
| (5) | 힌트 문구를 문항 단위로 둘지 선택지 단위로 둘지 | 문항 단위 |
| (6) | "나와 N개 이상 겹친 사람" 의 N | 8 (시안). 퀴즈셋 문항 수가 바뀌면 같이 바꿀지 |

---

## 7. 회신 체크리스트

- [ ] 1~4번 API 를 이 모양으로 만들 수 있습니까? 바꾸실 필드가 있으면 적어 주세요.
- [ ] 공개 전 응답에서 `percent`·`isMinority`·`similarMemberCount` 를 null 로 막아 주실 수 있습니까?
- [ ] 그룹 방 `memberIds` 를 null 로 막아 주실 수 있습니까?
- [ ] `QUIZ` 메시지를 STOMP 로도 뿌려 주실 수 있습니까? 푸시 본문 문구는?
- [ ] 확인 (1)~(6) 답
- [ ] 예상 일정 (1·2 → 3 → 4·5 순서를 제안합니다)

---

## 부록. FE 쪽 위치 (참고용)

| 무엇 | 파일 |
|---|---|
| 계약 타입 | `src/features/records/model/types.ts` |
| 호출부 | `src/features/records/api/recordsApi.ts` |
| 목업(MSW) | `src/mocks/recordsData.ts` · `src/mocks/handlers.ts` |
| 1:1·그룹 분류 | `src/features/records/lib/roomAnswers.ts` |
| 기록 탭 화면 | `src/app/records/` · `src/features/records/containers/` |
| 대화방 연동 | `src/app/chat/one-on-one/[roomId]/_components/` · `src/app/chat/group/[roomId]/_components/` |
| 테스터 모드 플래그 | `src/shared/lib/featureFlags.ts` → `records: "tester"` |
| E2E | `cypress/e2e/records/` |
