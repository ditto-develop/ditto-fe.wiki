# BE 개발 요청서 — 앱(Capacitor) 전환: 푸시 · 네이티브 로그인

> **작성**: 2026-08-26 · FE
> **대상**: `ditto-develop/ditto-server`
> **정본**: [`docs/be-request-app-push-auth.md`](https://github.com/ditto-develop/ditto-fe/blob/feat/s3-migration/docs/be-request-app-push-auth.md) (리포지토리가 정본이고, 이 위키 페이지는 사본입니다)
> **관련**: [BE 개발 요청서(본편)](BE-Request) · FE 커밋 `141b005`

기존 [BE-Request](BE-Request)와 **별개 건**입니다. 앱 전환에 필요한 항목만 모았습니다.

---

## 0. 배경 — 무엇이 왜 필요한가

Ditto FE를 **Capacitor 기반 하이브리드 앱**으로 전환했습니다. 구조는 이렇습니다.

- 화면은 **전부 기존 웹 그대로**입니다. 앱은 이미 배포된 `https://ditto.pics`를 웹뷰로 엽니다
  (원격 URL 로드). 웹 배포 파이프라인·도메인·CORS 설정을 **하나도 바꾸지 않았습니다.**
- 웹 접속은 그대로 살아 있습니다. 앱과 웹이 **같은 번들, 같은 배포물**입니다.
- 네이티브로 가는 것은 **푸시 알림과 (2단계) 소셜 로그인** 둘뿐입니다.

FE 앱 셸은 구현·머지 완료됐고, 아래 **A·B가 없어서 푸시 기능만 비활성 플래그로 꺼둔 상태**입니다.
BE가 도착하면 FE는 환경변수 하나(`NEXT_PUBLIC_PUSH_ENABLED=true`)만 켜면 됩니다.

## 이 문서 읽는 법

[BE-Request](BE-Request)와 같은 태그를 씁니다. **[확인]은 코드 작업이 아니라 답만 주시면 되는 항목**입니다.

| 태그 | 의미 |
|---|---|
| **[개발]** | 새 엔드포인트가 필요합니다 |
| **[확인]** | 구현 없이 "이렇게 갑니다" 답만 주시면 됩니다 |

경로·스키마는 **FE 제안**입니다. BE 관례에 맞게 바꾸셔도 되고, 확정된 형태만 알려주시면 FE가 맞춥니다.

## 요약

| # | 항목 | 태그 | 우선 | 블로킹 대상 |
|---|---|---|---|---|
| **A** | 디바이스 토큰 등록/해제 API | 개발 | **P1** | 푸시 전체 |
| **B** | FCM/APNs 발송 인프라 + payload 계약 | 개발 | **P1** | 푸시 전체 |
| **C** | 앱에서의 refreshToken 전략 | **확인** | P1 | 앱 세션 유지 |
| **D** | 네이티브 소셜 로그인 토큰 교환 | 개발 | P3 | 2단계(선택) |

**A·B가 이번 분기 밖이라면 D도 보류해도 됩니다.** 앱 1차 출시는 A~D 없이도 가능합니다
(웹뷰 + 기존 리다이렉트 로그인 + 폴링 알림). 다만 그 앱은 **푸시가 없으므로
백그라운드에서 채팅 메시지를 받지 못합니다** — 앱의 실질적 가치가 거의 없습니다.
우선순위를 매긴다면 **A → B → C → D**.

> `INTEGRATION-TODO.md`에 "성사·개방 푸시 알림 — 이번 분기 밖, FCM 인프라 자체가 없다"로
> 정리해 둔 항목이 바로 A·B입니다. 분기 계획에 없다면 그 사실만 회신해 주셔도 됩니다.
> FE는 그에 맞춰 앱 출시 시점을 다시 잡겠습니다.

---

## A. 디바이스 토큰 등록/해제 API

### A-1. 등록

```
POST /api/v1/notifications/devices
Authorization: Bearer <accessToken>
X-API-Key: <key>
Content-Type: application/json
```

```jsonc
// Request
{
  "token": "fcm_or_apns_device_token_string",
  "platform": "IOS"   // "IOS" | "ANDROID"
}
```

```jsonc
// Response 200
{ "success": true, "data": { "registered": true } }
```

**요청드리는 것**

- **멱등이어야 합니다.** 같은 `(회원, token)` 조합으로 재호출해도 200이고 행이 늘지 않아야 합니다.
  앱은 실행할 때마다 등록을 호출합니다(OS가 토큰을 재발급할 수 있어서 매번 확인이 필요).
- **한 회원이 여러 기기를 가질 수 있다.** 폰 + 태블릿, 기기 교체 등. 회원당 1행으로 덮어쓰지 말아 주세요.
- **한 토큰은 한 회원에게만 붙어야 한다.** 기기 하나에서 A가 로그아웃하고 B가 로그인하면
  그 토큰의 소유자는 B로 **이전**되어야 합니다. 안 그러면 B의 기기로 A의 알림이 갑니다(개인정보 사고).
  → 등록 시 `token`이 이미 다른 회원에게 있으면 그 행을 현재 회원으로 갱신하는 것이 안전합니다.

### A-2. 해제

```
DELETE /api/v1/notifications/devices/{token}
Authorization: Bearer <accessToken>
```

- 로그아웃·탈퇴 시 호출합니다.
- 내 토큰이 아니면 404. 이미 없으면 204/200 (멱등).

### A-3. 죽은 토큰 정리

FCM/APNs가 발송 시 `NotRegistered` / `Unregistered` / HTTP 410을 돌려주면 해당 행을 삭제해 주세요.
앱 삭제한 기기로 계속 쏘면 발송 실패율이 올라가고 결국 프로젝트가 스로틀링됩니다.

---

## B. 푸시 발송 인프라 + payload 계약

### B-1. 발송 트리거

기존 인앱 알림(`GET /api/v1/notifications`)이 생성되는 **바로 그 지점**에서 푸시도 함께 나가면 됩니다.
알림 타입은 이미 FE가 아는 것과 동일합니다:

| 타입 | 푸시 필요성 |
|---|---|
| `CHAT_MESSAGE` | **최우선.** 앱이 백그라운드면 STOMP 소켓이 끊겨서 푸시 없이는 메시지를 아예 못 받습니다 |
| `MATCH_RESULT` | 높음 |
| `GROUP_FORMED` | 높음 |
| `REMATCH_MATCHED` | 높음 |
| `CHAT_ENDING_SOON` | 중간 |
| `REVIEW_REQUEST` | 중간 |
| `SYSTEM_NOTICE` | 낮음 |

### B-2. payload 계약 (중요)

```jsonc
{
  "notification": {
    "title": "새 메시지",
    "body": "상대방이 메시지를 보냈어요"
  },
  "data": {
    "deepLink": "/chat/one-on-one/305/",   // ★ FE가 이 값으로 화면을 연다
    "notificationId": "8821",
    "type": "CHAT_MESSAGE"
  }
}
```

- **`data.deepLink`는 반드시 슬래시로 시작하는 앱 내부 경로**이거나
  `https://ditto.pics/...` 전체 URL이어야 합니다. FE가 호스트를 검증하고
  (`ditto.pics` / `www.ditto.pics` / `test.ditto.pics`만 허용) 그 외에는 무시합니다.
- **경로 끝에 슬래시를 붙여 달라** (`/chat/one-on-one/305/`). FE가 `trailingSlash: true`로
  export 되어 있어 슬래시 없는 경로는 리다이렉트를 한 번 더 탑니다.
- `data` 값은 **전부 문자열**이어야 합니다 (FCM 제약). 숫자를 그대로 넣지 말아 주세요.

### B-3. 뱃지 카운트

가능하면 iOS payload에 `badge` 값을 넣어 주세요. 값은 기존
`GET /api/v1/notifications/unread-count`와 **같은 기준(최근 30일 미읽음)** 이어야
인앱 뱃지와 앱 아이콘 뱃지가 어긋나지 않습니다.

### B-4. 확인 필요

- FCM 프로젝트/APNs 인증서는 누가 발급·보관하시나요? (FE는 앱 번들 ID `pics.ditto.app`를 씁니다)
- Android는 `google-services.json`, iOS는 APNs 키가 앱 빌드에 들어가야 합니다. 전달 경로 협의 요청드립니다.

---

## C. 앱에서의 refreshToken 전략 — **확인 요청**

현재 refreshToken은 BE가 HttpOnly 쿠키로 관리하고, FE는 401 시
`POST /api/v1/users/auth/refresh`를 `credentials: 'include'`로 호출합니다.

앱은 웹뷰가 **`https://ditto.pics`를 그대로 열기 때문에**, API(`api.ditto.pics`)와
**같은 사이트(registrable domain 동일)** 입니다. 따라서 `SameSite=Lax`여도 쿠키가 전송되고
**웹과 동일하게 동작할 것으로 예상**합니다.

> 앞서 우려했던 "서드파티 쿠키 차단" 문제는 로컬 번들(`capacitor://localhost`) 방식일 때의
> 이야기이고, 원격 URL 로드를 택했기 때문에 해당하지 않습니다.

**확인해 주실 것 2가지입니다:**

1. refresh 쿠키의 `Domain` / `SameSite` / `Secure` 현재 설정값이 무엇인가?
   (`Domain=.ditto.pics`, `SameSite=Lax`, `Secure` 면 그대로 동작합니다)
2. **`SameSite=None`으로 바꾸지 말아 달라.** 앱을 위해 바꿀 필요가 없고,
   같은 번들이 웹에서도 돌기 때문에 웹의 CSRF 방어가 함께 약해집니다.

실제 기기(iOS WKWebView는 ITP가 있습니다)에서 FE가 검증하고 결과를 회신하겠습니다.
만약 검증에서 실패하면 그때 D의 브릿지 방식으로 전환을 요청드리겠습니다.

---

## D. 네이티브 소셜 로그인 토큰 교환 (2단계 — A·B 이후)

### 현재 흐름의 한계

지금 로그인은 브라우저 리다이렉트 전용입니다:

```
FE: window.location.href = /api/v1/users/social-login/KAKAO
  → 카카오 → BE 처리 → /auth/callback?accessToken=...&signupRequired=... 로 리다이렉트
```

이 흐름은 **앱 웹뷰에서도 그대로 동작합니다** (allowNavigation에 카카오 도메인을 등록해 뒀습니다).
그래서 1차 출시에는 문제가 없습니다. 다만 네이티브 카카오 SDK를 쓰면
**카카오톡 앱으로 바로 넘어가는 로그인**이 되어 전환율이 유의미하게 오릅니다.

### 요청 스펙

```
POST /api/v1/users/social-login/kakao/native
X-API-Key: <key>
Content-Type: application/json
```

```jsonc
// Request — 네이티브 카카오 SDK가 받은 액세스 토큰
{ "accessToken": "kakao_sdk_access_token" }
```

```jsonc
// Response 200 — 기존 리다이렉트 콜백과 동일한 정보를 JSON으로
{
  "success": true,
  "data": {
    "accessToken": "ditto_jwt",
    "signupRequired": false,
    "sanctioned": false
  }
}
```

**요청드리는 것**

- 기존 리다이렉트 엔드포인트는 **삭제하지 말아 주세요.** 웹의 유일한 로그인 경로입니다.
  이건 *추가*이지 대체가 아닙니다.
- `signupRequired` / `sanctioned` 분기 의미는 현재 콜백 쿼리파라미터와 동일하게 유지.
- refreshToken은 이 응답에서도 동일하게 `Set-Cookie`로 내려주시면 됩니다.

---

## E. FE 준비 상태 (참고)

BE 작업 시 FE가 이미 어떤 계약으로 코딩해 뒀는지 참고용입니다:

| 파일 | 내용 |
|---|---|
| `src/shared/lib/native/pushNotifications.ts` | A-1/A-2 호출부 구현 완료. `NEXT_PUBLIC_PUSH_ENABLED` 플래그로 꺼둠 |
| `src/shared/lib/native/appShell.ts` | B-2의 `deepLink` 파싱 + 호스트 검증 구현 완료 |
| `src/shared/lib/native/platform.ts` | 웹/앱 분기. 웹에서는 전부 no-op |
| `capacitor.config.ts` | 앱 번들 ID `pics.ditto.app`, 원격 URL 로드 설정 |

스펙에 이견이 있으면 **구현 전에 알려 주세요.** FE가 계약에 맞춰 이미 코드를 넣어 둔 상태라
스펙이 바뀌면 위 4개 파일을 함께 고쳐야 합니다.
