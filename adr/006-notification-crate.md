# ADR-006: OS 네이티브 알림 크레이트 `notify-rust` 채택

- **상태**: Accepted
- **일자**: 2026-08-14

## 배경

마감 임박 알림(FR-NOTIFY-001)을 3개 OS(Windows/macOS/Ubuntu) 각각의 네이티브 토스트로 보내야 하는데, [지원 플랫폼 범위](rooster-req-platform) 요구사항상 "플랫폼별 분기 없이(또는 최소 분기로)" 동작해야 한다.

## 결정

`notify-rust` 크레이트 하나로 3개 OS를 전부 처리한다 — macOS는 `mac-notification-sys`, Windows는 WinRT 토스트(`tauri-winrt-notification`), Linux는 `zbus`로 D-Bus 알림을 각각 내부적으로 호출하고, 우리 코드는 `Notification::new().summary(..).body(..).show()` 하나로 통일한다.

## 검토한 대안

- **OS별 직접 바인딩**(예: macOS는 `objc2`로 직접, Windows는 `windows-rs`로 직접, Linux는 `zbus`를 직접): 크레이트 하나보다 세밀한 제어가 가능하지만, 3개 OS 각각의 알림 API를 직접 배우고 유지보수해야 해서 "최소 분기" 요구사항과 반대 방향이라 채택하지 않음.

## 결과

- **알림 발송은 동기 API로 통일**: 플랫폼마다 비동기 지원 범위가 달라서(macOS의 `show_async()`는 `preview-macos-un` 기능 뒤에만 있고, Windows는 애초에 동기 API만 제공) 3개 OS 공통분모인 동기 `show()`를 쓰고, tokio 런타임을 막지 않도록 `spawn_blocking`으로 감싼다.
- **Windows만 `app_id`를 명시적으로 설정하는 최소 분기 하나가 필요**: `app_id`를 안 주면 Windows는 토스트 발신자가 "Windows PowerShell"로 표시된다(크레이트가 `Toast::POWERSHELL_APP_ID`로 폴백). Linux는 실행 파일명이 기본 appname이라 문제없음. 완전한 AUMID 등록(전용 아이콘 등)은 OS 서비스 등록이 이뤄지는 Phase 5에서 다룬다.
- **macOS는 번들 없는 CLI 바이너리라 레거시 API(`NSUserNotificationCenter`)만 쓸 수 있다**: 최신 API(`UNUserNotificationCenter`, `preview-macos-un` 기능)는 `NSBundle.mainBundle().bundleIdentifier()`가 있어야 하는데 우리 바이너리는 `.app` 번들이 아니라 항상 `Error::NoBundleIdentifier`로 실패한다 — 시도했다가 채택하지 않음. 레거시 API는 앱 이름을 못 찾으면 `com.apple.Finder`로 위장해서 보낸다(`mac-notification-sys`의 `get_bundle_identifier_or_default` 폴백) — 즉 macOS 시스템 설정의 알림 목록에는 "rooster"가 아니라 **Finder**로 나타난다.
- **검증 범위(macOS)**: 처음엔 API 호출이 에러 없이 성공하는데도 화면에 아무것도 안 떠서, 테스트 실행 환경(에이전트 sandbox가 GUI 세션에 제대로 연결 안 됐을 가능성) 문제인지 의심했다. 실제 원인은 이 Mac에서 **Finder의 알림 권한이 꺼져 있었던 것**이었다 — macOS는 권한이 꺼진 앱의 알림 요청을 에러 없이 조용히 버린다. 사용자가 시스템 설정에서 Finder 알림을 켜자 실제로 토스트가 뜨는 것까지 확인(2026-08-14) — 코드 자체는 정상 동작하고, 발신자가 Finder로 위장돼 보이는 것만 알려진 한계.
- **Windows/Ubuntu 검증 범위**: 이 환경엔 해당 OS용 C 크로스컴파일 툴체인이 없어(cc-rs가 `x86_64-w64-mingw32-gcc`/`x86_64-linux-gnu-gcc`를 못 찾음) 실제 빌드·화면 표시 확인은 못 했다 — `guidelines/testing`의 "개발 머신(macOS) 기준 검증" 방침대로 실제 환경에서 사용자가 수동 확인해야 한다.
- **"Finder 위장" 문제의 진짜 해결책은 Phase 5**: `rooster` 고유 정체성(진짜 `CFBundleIdentifier`)으로 알림을 보내려면 `Rooster.app/Contents/{Info.plist, MacOS/rooster}` 형태의 정식 `.app` 번들이 필요하다. 이 번들링은 실행되는 네이티브 바이너리 자체는 그대로고 Info.plist(수 KB) 정도만 추가되는 수준이라 리소스 소모는 무시할 만하며, 어차피 Phase 5(OS 서비스 등록/launchd)가 실행 경로를 결정하는 작업과 자연스럽게 합쳐진다 — 그때 가서 `Notification::new().app_id(...)`(또는 번들 컨텍스트에서의 `UNUserNotificationCenter` 전환)를 재검토한다.
