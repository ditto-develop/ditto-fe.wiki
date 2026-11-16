# 앱 빌드 안내 — Faro 오프라인 화면 진단 (PR #33)

다음 앱 빌드(1.0.1 (9) 이후)부터 PR [#33](https://github.com/ditto-develop/ditto-fe/pull/33)(이슈 [#32](https://github.com/ditto-develop/ditto-fe/issues/32))의 네이티브·번들 변경이 함께 들어갑니다.
웹 쪽 Faro 수집은 2026-11-16 FE 배포로 이미 켜져 있고, **이 문서는 앱 빌드에만 필요한 작업**입니다.

## 왜 필요한가

앱을 열 때 "연결할 수 없어요 / 다시 시도"(`public/app-offline.html`) 화면이 뜨는데, 같은 시각 API·CloudFront 에러는 0건이었습니다.
Capacitor 는 메인 문서 로드가 실패하면 에러 종류를 가리지 않고 이 화면을 띄우고, 무슨 에러였는지 화면에 넘기지 않아 원인을 알 수 없었습니다.
이번 빌드부터 에러 코드가 화면에 넘어가고, 그 기록이 Grafana Faro 로 수집됩니다.

## 빌드 전에 할 일

1. `.env.local` 에 수집 주소를 넣는다. 공개 값이라 커밋돼도 문제는 없지만, `.env.local` 관례를 따른다.
   ```
   NEXT_PUBLIC_FARO_URL=https://faro-collector-prod-ap-northeast-0.grafana.net/collect/d21625316a8a31036e777c775d2315ab
   ```
   - 비어 있어도 빌드는 성공한다. 그 경우 오프라인 화면 기록만 꺼진다(`scripts/inject-offline-faro.mjs` 가 자리표시자를 그대로 둔다).
2. `npm run cap:sync`
3. 빌드 결과의 `ios/App/App/public/app-offline.html`(Android 는 `android/app/src/main/assets/public/app-offline.html`)에 `faro-collector` 주소가 들어갔는지 확인한다. `__FARO_COLLECTOR_URL__` 이 남아 있으면 1번이 빠진 것이다.

## ⚠️ 컴파일 확인이 안 된 코드

작성한 PC 에 Xcode·Android SDK 가 없어 **네이티브 코드는 컴파일을 못 해 봤습니다.** 빌드가 깨지면 이슈 #32 에 남겨 주세요.

| 파일 | 변경 |
|---|---|
| `ios/App/App/SceneDelegate.swift` | 기존 `CancelTolerantNavigationDelegate`(571d3b8)에 에러 코드 전달을 얹음. 취소(-999)·이동 중단(102) 무시는 그대로. 나머지 실패는 `app-offline.html?code=&domain=&url=` 로 연다 |
| `android/app/src/main/java/pics/ditto/app/MainActivity.java` | `OfflineAwareWebViewClient`(BridgeWebViewClient 상속)를 `setWebViewClient` 로 붙임. 메인 프레임 실패 시 `?code=&domain=&desc=&url=` 을 붙여 연다 |
| `public/app-offline.html` | 화면이 뜬 시각·에러 코드·온라인 여부·복구까지 걸린 시간을 기록 |

`url` 은 쿼리를 지운 경로만 넘긴다(OAuth `code=` 같은 값이 실리지 않게).

## 동작이 바뀌는 점

- **iOS:** 오프라인 화면이 기록을 직접 못 보낸다(Faro 허용 출처는 http·https 만 받아 `capacitor://localhost` 가 CORS 에 막힘). 그래서 돌아갈 때 `history.back()` 대신 **실패했던 화면을 다시 열고**, 주소의 `offline_diag` 쿼리로 기록을 넘긴다. 웹이 받아 Faro 로 보내고 주소에서 지운다. 그 화면의 이전 상태(스크롤 등)는 유지되지 않는다.
- **Android:** `https://localhost` 를 허용 출처에 넣어 직접 보낸다. 돌아가는 방식은 기존과 같다.
- 두 플랫폼 모두 원래 에러 화면이 열린 직후 정보가 붙은 주소로 다시 열려 **한 번 깜빡일 수 있다.**
- iOS 는 취소(-999)를 무시하므로, 취소 뒤에 이어지는 이동이 없으면 이전 화면(첫 실행이면 빈 화면)이 그대로 남는다.

## 빌드 후 확인 방법

1. 앱을 완전히 종료하고 **비행기 모드**를 켠다.
2. 앱을 연다 → "다시 시도" 화면이 뜬다.
3. 비행기 모드를 끈다 → 잠시 뒤 저절로 원래 화면으로 돌아간다.
4. Grafana → Frontend Observability → `ditto-fe`(앱 614)에서 아래 이벤트를 찾는다.
   - `offline_page_shown`: `error_code` 가 `-1009`(인터넷 연결 없음) 근처 값이어야 한다. `unknown` 이면 네이티브 변경이 안 들어간 빌드다.
   - `offline_page_left`: `trigger`(probe/button), `elapsed_ms`
   - iOS 는 `app_offline` 도메인 이벤트가 앱 복귀 뒤(웹이 대신 보냄)에 들어온다.

Loki 로 직접 볼 때: 데이터소스 `grafanacloud-logs`, `{app_id="614"} |= "offline_page"`.

## 수집하지 않는 것

Session Replay(화면 녹화)와 end user data collection 은 끄고, 회원 정보·위치는 붙이지 않는다. 주소의 쿼리·해시는 보내기 전에 지운다(`src/shared/lib/observability/scrub.ts`).
