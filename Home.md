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

## 참고

- 리포지토리: [ditto-develop/ditto-fe](https://github.com/ditto-develop/ditto-fe) (개발 브랜치 `feat/s3-migration`)
- staging: https://test.ditto.pics · production: https://ditto.pics
