# 자동 실행 (자체 등록)

## 개요

로그인 시 자동 실행 등록을 트레이 앱 바이너리 자체가 담당한다([FR-PANEL-021](panel-req-lifecycle)). 엔진이 이슈 #29에서 반려했던 것과 같은 성격의 기능이지만, GUI 앱이라는 맥락 차이 때문에 이번엔 채택했다 — 자세한 판단 근거는 [ADR-007](007-panel-companion-stack) 참조.

## 결정 사항

- **OS별 구현**:
  - **macOS**: `~/Library/LaunchAgents`에 LaunchAgent plist를 앱이 직접 작성하고 `launchctl load`(또는 `SMAppService` API)를 호출한다.
  - **Windows**: 사용자 시작 프로그램 등록 — 레지스트리 `HKCU\...\Run` 키 또는 시작 프로그램 폴더 바로가기 중 구현 시 확정한다.
  - **Ubuntu**: XDG 자동시작 표준(`~/.config/autostart/*.desktop`)을 따른다.
- **설정 화면 체크박스가 트리거**: 별도 설치 스크립트나 CLI 서브커맨드 없이, 앱 설정 UI의 토글이 바로 등록/해제 함수를 호출한다.
- **엔진과 무관**: 이 등록 로직은 트레이 앱 자신의 자동 실행만 다룬다 — 엔진의 launchd/systemd/작업 스케줄러 등록([lifecycle](rooster-arch-lifecycle))과는 완전히 별개 메커니즘이며 서로 관여하지 않는다.

## 제약사항

- OS별 구현이 필요해 플랫폼 분기가 3갈래로 늘어난다 — 이건 이 기능의 성격상(OS마다 자동 실행 등록 방식이 원래 다름) 불가피한 분기로 본다.
- Ubuntu는 [FR-PANEL-022](panel-req-lifecycle)에 따라 best-effort이므로, XDG autostart가 실제로 모든 데스크톱 환경에서 동작하는지는 보장하지 않는다.

## 관련 ADR

- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack)
