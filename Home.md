# ditto-fe wiki

## 문서

- **[BE 개발 요청서](BE-Request)** — 백엔드에 요청할 API 항목 정리.
  `[개발]` / `[확장]` / `[확인]` 세 종류로 태깅했고, 코드 없이 답만 주면 되는
  `[확인]` 항목을 앞쪽에 뒀습니다. 회신 체크리스트는 문서 맨 아래 부록 B.

- **[BE 개발 요청서 — 앱 전환](BE-Request-App)** — Capacitor 앱 전환에 필요한
  푸시 알림 · 네이티브 로그인 항목. 본편과 **별개 건**입니다.
  `[확인]` 항목(C. refreshToken 전략)은 답만 주시면 됩니다.

- **[BE 개발 요청서 — 매칭 후보 소개노트](BE-Request-Intro-Notes)** — 소개노트 열람 권한
  1건(`GET /users/{id}/intro-notes`). **P0**, 매칭 결과 → 소개노트 화면이 지금 빈 카드로
  뜹니다. 권한 조건 한 줄이라 회신도 체크리스트 5개면 끝납니다.

- **[BE 개발 요청서 — 매칭 후보가 "이번 주 것"인지](BE-Request-Weekly-Matching-Type)** — 그룹 매칭
  연동(서버 PR #174) 과정에서 나온 2건. 후보 조회가 주차를 안 보고 **타입별 최신 완주 퀴즈셋**을
  찾아서, 격주 운영이면 매주 반대 타입이 **지난 사이클 후보**를 200으로 내려줍니다.
  응답에 주차만 넣어 주시면 됩니다. **P1**.

- **[BE 개발 요청서 — 삭제 API·프로필 수정 필드](BE-Request-Delete-And-Profile-Edit)** — 알림 삭제,
  완료된 대화방 숨김, 프로필 수정 가능 필드 확장 3건. 삭제 두 건은 FE 가 **기기 로컬 숨김**으로
  우회해 먼저 냈지만 기기마다 어긋나고, 프로필 수정은 받아 줄 필드가 없어 화면을 못 냈습니다. **P2**.

- **[BE 개발 요청서 — 8.1 퀴즈 기록 · 대화방 "우리의 답변"](BE-Request-Quiz-Records)** — 새 "기록" 탭
  (지난 퀴즈·내 답·선택 비율·소수 의견)과 대화방의 같은 답/다른 답·첫 대화 힌트·질문 보내기에 필요한
  API 4건 + 어드민 힌트 문구 1건, 확인 6건. 지금 운영 BE 로는 지난 퀴즈의 내 답조차 읽을 수 없습니다
  (`quiz-progress/quiz-sets/{id}` 가 활성 퀴즈셋만 허용). FE 는 이 계약대로 만들어 **테스터 모드 뒤에 숨겨**
  두었습니다. **P1**.

## 참고

- 리포지토리: [ditto-develop/ditto-fe](https://github.com/ditto-develop/ditto-fe) (개발 브랜치 `feat/s3-migration`)
- staging: https://test.ditto.pics · production: https://ditto.pics
