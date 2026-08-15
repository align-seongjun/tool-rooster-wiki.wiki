# Phase 5 — 패널 자체 macOS 앱 설치

**목표**: v0.1.0 macOS 실사 중 발견한 갭 — 엔진은 `.app`으로 제대로 설치되지만 패널 자신은 압축을 푼 임시 위치에 그대로 남는 문제를 해결한다([FR-PANEL-024](panel-req-lifecycle), [panel-arch-bundled-install](panel-arch-bundled-install) 참조). macOS만 다룬다.

---

## 작업 항목

1. `panel_install` 모듈 — `~/Applications/RoosterPanel.app/Contents/MacOS/rooster-panel` 기준 설치 여부 확인(`is_installed`), 현재 실행 파일을 그 경로로 복사 + `Info.plist`(`CFBundleIdentifier: io.github.align-seongjun.rooster-panel`, `LSUIElement: true`) 작성 + `lsregister -f`로 LaunchServices 등록(`install`)
2. 설정 화면에 "Applications에 설치" 버튼 추가 — 이미 설치된 경로에서 실행 중이면 "설치됨" 표시로 버튼 숨김, 아니면 버튼 노출 + 클릭 시 설치 실행 결과 표시
3. `autostart::macos::enable()`이 LaunchAgent 바이너리 경로를 고를 때 설치된 경로가 있으면 그쪽을 우선하도록 수정(설치 안 됐으면 기존처럼 `current_exe()`)

## 완료 기준

- 압축을 푼 임시 위치(예: `~/Downloads/...`)에서 패널 실행 → "Applications에 설치" 클릭 → `~/Applications/RoosterPanel.app` 생성, Info.plist 내용 확인
- 그 상태에서 자동 실행 체크박스를 켜면 LaunchAgent plist의 `ProgramArguments`가 임시 경로가 아니라 `~/Applications/RoosterPanel.app/...`을 가리키는지 확인
- Windows/Linux는 범위 밖
