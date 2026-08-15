# Phase 5 — 패널 자체 macOS 앱 설치

**목표**: v0.1.0 macOS 실사 중 발견한 갭 — 엔진은 `.app`으로 제대로 설치되지만 패널 자신은 압축을 푼 임시 위치에 그대로 남는 문제를 해결한다([FR-PANEL-024](panel-req-lifecycle), [panel-arch-bundled-install](panel-arch-bundled-install) 참조). macOS만 다룬다.

**방향 전환 기록**: 앱 내 "Applications에 설치" 버튼(자기 자신을 복사)을 먼저 구현했으나(이슈 #21~#23), 사용자가 macOS 표준 dmg 드래그 설치 경험을 원해 릴리스 패키징 단계에서 `.app` 번들 + dmg를 만드는 방식으로 최종 교체(이슈 #24). #21~#23은 not planned로 종료.

---

## 작업 항목

1. `packaging/macos/Info.plist` 정적 파일 추가 — `CFBundleIdentifier: io.github.align-seongjun.rooster-panel`(자동 실행 LaunchAgent 라벨과 통일), `LSUIElement: true`
2. `release.yml` macOS 잡 수정 — `RoosterPanel.app` 번들(`Contents/MacOS` + `Contents/Resources/engine`에 엔진 릴리스 자산 내장) 구성 후 `hdiutil create`로 `Applications` 심볼릭 링크와 함께 dmg 생성. 자산명 `.zip` → `.dmg`
3. `engine_install.rs`의 `script_path()`를 macOS에서 `Contents/Resources/engine/`을 보도록 수정(Windows/Linux는 기존 형제 디렉토리 방식 유지)

## 완료 기준

- 로컬에서 `release.yml`과 동일한 절차로 dmg 생성 → `hdiutil attach`로 마운트해 `RoosterPanel.app` + `Applications` 심볼릭 링크 레이아웃 확인
- `Contents/MacOS/rooster-panel`에서 실행 시 `../Resources/engine/install.sh`를 정확히 찾아 실행하는지 확인
- 실제 태그 릴리스로 CI가 dmg를 정상 생성하는지, 드래그 설치 후 "엔진 설치" 버튼이 실제 엔진 자산으로 동작하는지 확인
- Windows/Linux는 범위 밖
