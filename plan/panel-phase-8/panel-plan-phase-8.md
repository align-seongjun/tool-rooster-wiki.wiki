# Phase 8 — 패널에서 엔진 자동 실행 관리

**목표**: 패널이 엔진을 편하게 쓰기 위한 도구인데, 엔진의 로그인 시 자동 실행 등록/해제를 위해 매번 설치 스크립트를 다시 찾아 실행해야 했던 불편을 해소한다 — 설정 화면 체크박스 하나로 처리([FR-PANEL-027](panel-req-lifecycle), [ADR-010](010-panel-manages-engine-autostart) 참조).

---

## 작업 항목

1. **엔진 자동 실행 등록/해제 모듈** — `src/engine_autostart/{macos,windows,linux}.rs`. 엔진 배포 스크립트를 shell-out하는 대신, 패널이 plist/unit/task 등록 로직을 자기 코드에 직접 구현(패널 자신의 `src/autostart/*`와 같은 패턴). 켜기/끄기 둘 다 등록/해제만 하고 지금 실행 중인 엔진 프로세스는 안 건드림.
2. **설정 화면에 체크박스 연결** — "엔진도 로그인 시 자동 실행", `UiAction::SetEngineAutostart`.

## 완료 기준

- 각 항목은 이슈 #52~#53에 개별 완료 기준 기록
- macOS에서 실제로 9일째 실행 중이던 엔진 LaunchAgent를 대상으로 disable→enable 왕복 테스트 — 생성된 plist가 원본과 값 전부 일치, 테스트 내내 엔진 프로세스가 안 끊김, launchctl 등록 상태 유지 확인
- release 빌드로 설정 화면 체크박스 켜기/끄기까지 실제 확인
- Windows/Linux는 코드 리뷰까지 — 사용자가 추후 실기 확인
