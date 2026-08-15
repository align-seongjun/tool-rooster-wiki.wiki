# 배포 — 엔진 번들 + 설치 경험

## 개요

패널 릴리스 자산 하나만 받아도 엔진 설치 스크립트까지 같이 받을 수 있도록, 릴리스 패키징 단계에서 엔진의 릴리스 자산을 그대로 가져와 함께 담는다([ADR-008](008-panel-bundles-engine-release) 참조). **설치 자체(엔진/패널 모두)는 패널 앱이 대신 실행하지 않는다** — 사용자가 다운로드한 패키지 안의 스크립트를 직접 실행한다. 상세 절차는 [INSTALL.md](https://github.com/align-seongjun/tool-rooster-panel/blob/main/INSTALL.md)(릴리스 페이지 본문으로도 노출)에 정리한다.

## 결정 사항

### 릴리스 자산 구조

패널 바이너리(또는 macOS는 `.app` 번들)와 엔진 릴리스 자산이 항상 **같은 최상위**에 나란히 온다 — 패널이 대신 찾아 실행하지 않고 사용자가 직접 찾아 실행해야 하므로, 숨겨진 위치(예: `.app` 내부)에 두지 않는다는 원칙이다.

```
# Windows(zip)/Linux(tar.gz)
rooster-panel[.exe]
install.ps1 / uninstall.ps1      (Windows만)
engine/
├── rooster[.exe]
├── install.sh 또는 register-task.ps1 (+ uninstall)
└── Info.plist, *.plist.template / rooster.service (OS별로 다름 — rooster-arch-lifecycle 참조)

# macOS(dmg)
RoosterPanel.app/
Applications -> /Applications      (심볼릭 링크)
engine/                            (.app 밖 — Finder에서 바로 보임)
```

### CI 워크플로우

패널의 GitHub Actions 릴리스 워크플로우(`v*` 태그 트리거, 엔진의 [release.yml](https://github.com/align-seongjun/tool-rooster-engine/blob/main/.github/workflows/release.yml)과 동일한 3-OS 매트릭스 구조를 따름)가 각 OS 잡에서:

1. 패널을 `cargo build --release`로 빌드
2. `gh release download --repo align-seongjun/tool-rooster-engine <최신 태그> --pattern <해당 OS 자산 패턴>`으로 엔진 릴리스 자산을 받아 `engine/`에 압축 해제
3. OS별로 패키징(아래 참조) 후 GitHub Release에 첨부, 릴리스 노트는 `INSTALL.md`를 `body_path`로 그대로 사용(3개 OS 잡이 각각 같은 내용으로 덮어써도 무방)

2단계는 기본 `GITHUB_TOKEN`(자신의 레포로 범위가 한정됨)으로는 private인 `tool-rooster-engine`의 Release를 못 읽으므로, 두 레포 모두에 read 권한이 있는 PAT를 패널 레포 시크릿(`ENGINE_REPO_PAT` 등)으로 등록해 사용한다.

### 엔진 미설치 시 패널의 역할 (FR-PANEL-023)

패널은 엔진 설치를 실행하지도, 폴더를 열어 안내하지도 않는다 — `/status` 폴링이 실패하면 "연결 안 됨" 상태에 "다운로드한 패키지의 `engine/install.sh`(또는 `register-task.ps1`)를 실행해주세요"라는 안내 텍스트만 표시한다.

이전에는 설정 화면의 "엔진 설치" 버튼이 번들된 스크립트를 대신 실행해줬으나(engine_install.rs 모듈), macOS dmg로 전환하며 엔진 자산이 `.app` 내부(Finder에 안 보이는 위치)에 들어가게 되자 "패널이 대신 처리"가 오히려 사용자에게 불투명하다고 판단해 제거했다 — 엔진 자산을 `.app`/실행 파일 밖 최상위로 꺼내는 것과 세트로 진행한 결정이다.

### 패널 자체 macOS 앱 설치 (FR-PANEL-024)

v0.1.0 macOS 실사([panel-plan-phase-4](panel-plan-phase-4) 완료 기준) 중 발견한 갭 — 엔진은 설치 스크립트로 `.app`으로 설치되지만, 패널 자신은 압축을 푼 자리(예: `~/Downloads/rooster-panel-macos-arm64/`)에 그대로 남는다. 그 상태로 "로그인 시 자동 실행"을 켜면 LaunchAgent가 그 임시 경로를 그대로 가리키게 돼, 나중에 그 폴더를 지우면 자동 실행이 조용히 깨진다.

**결정(최종)**: 앱 내 "설치" 버튼으로 자기 자신을 Applications에 복사하는 방식을 먼저 구현했으나(panel_install 모듈), 사용자가 macOS 표준 dmg 드래그 설치(.app + Applications 심볼릭 링크 — 흔히 쓰는 그 설치 경험) 쪽을 원해 최종적으로는 **릴리스 패키징 단계에서 `.app` 번들 + dmg를 만드는 방식**으로 교체했다. 이러면 배포되는 유일한 경로가 항상 정식 설치(Applications로 드래그)뿐이라, "임시 위치에서 실행 중일 수 있다"는 전제 자체가 사라져서 자동 실행 경로 우선순위 같은 별도 처리도 필요 없어진다 — 앱 내 설치 버튼 관련 코드(panel_install 모듈)는 커밋했다가 되돌렸다.

- `release.yml`의 macOS 잡이 `RoosterPanel.app` 번들(`Contents/MacOS/rooster-panel`, `Contents/Info.plist`)을 구성하고, `engine/`은 `.app` **밖**(dmg 최상위)에 둔 뒤 `hdiutil create`로 `/Applications` 심볼릭 링크와 함께 dmg를 만든다.
- `Info.plist`는 `packaging/macos/Info.plist` 정적 파일(엔진의 기존 관례와 동일한 패턴). `CFBundleIdentifier: io.github.align-seongjun.rooster-panel`(자동 실행 LaunchAgent 라벨과 동일한 이름 — [panel-arch-autostart](panel-arch-autostart) 참조), `LSUIElement: true`(Dock 아이콘 없음).
- ad-hoc 서명(`codesign --force --deep -s -`)을 추가했으나, **실측 결과 브라우저 다운로드로 quarantine이 걸린 상태에서는 Gatekeeper의 "손상되었습니다" 차단을 못 풀고 우회 옵션(우클릭 열기 등)도 안 뜬다** — 완전한 해법은 유료 Developer ID 서명+공증뿐이다. 이 문제는 유닉스 실행파일이 아니라 `.app`(Finder의 `LSOpenURLsWithRole` 실행 경로)일 때만 발생함을 확인 — 터미널에서 직접 실행하면 Gatekeeper 전체 검사 자체를 안 탄다. 본인 전용 배포이므로 서명/공증 대신 **CLI(`gh release download`)로 받아 애초에 quarantine이 안 붙게 하는 것**으로 우회한다(`INSTALL.md`에 안내).
- Windows/Linux의 동등 기능(제대로 된 설치 경험)은 별도로 다룬다 — Windows는 [FR-PANEL-026](panel-req-lifecycle)의 `install.ps1`, Linux는 범위 밖(best-effort).

## 제약사항

- 패널 릴리스는 같은 시점에 이미 존재하는 엔진 릴리스에 의존한다 — 엔진 릴리스가 없으면 패널 릴리스 빌드가 실패한다(순서: 엔진 태그·릴리스 → 패널 태그·릴리스).
- 두 레포 버전 호환성을 명시적으로 추적하지 않는다 — 항상 엔진의 "최신" 릴리스를 가져온다. 향후 엔진 API가 하위호환을 깨는 변경을 하게 되면 이 가정을 재검토해야 한다.
- 패널 자체 설치(정식 설치 경로 확보)는 macOS(dmg)와 Windows(install.ps1)만 다룬다 — Linux는 범위 밖.

## 관련 ADR

- [ADR-008: 패널 릴리스에 엔진 릴리스 자산을 번들](008-panel-bundles-engine-release)
- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack)
