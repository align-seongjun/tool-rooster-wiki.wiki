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
- **검증 범위**: 개발 머신(macOS)에서 API 호출이 에러 없이 성공하고 상태(`status`)에 반영되는 것까지 확인. 이 환경엔 Windows/Ubuntu용 C 크로스컴파일 툴체인이 없어(cc-rs가 `x86_64-w64-mingw32-gcc`/`x86_64-linux-gnu-gcc`를 못 찾음) 실제 빌드·화면 표시 확인은 못 했다 — `guidelines/testing`의 "개발 머신(macOS) 기준 검증" 방침대로 나머지 플랫폼은 실제 환경에서 사용자가 수동 확인해야 한다.
