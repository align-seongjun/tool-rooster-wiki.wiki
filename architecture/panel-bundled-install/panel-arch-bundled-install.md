# 배포 — 엔진 번들 설치

## 개요

패널 하나만 받아도 엔진까지 자연스럽게 설치되도록, 릴리스 패키징 단계에서 엔진의 릴리스 자산을 그대로 가져와 함께 담는다([ADR-008](008-panel-bundles-engine-release) 참조).

## 결정 사항

### 릴리스 zip 구조

패널 릴리스 zip/tar.gz은 패널 바이너리와 엔진 릴리스 자산(압축 해제된 상태)을 같은 최상위에 나란히 담는다.

```
rooster-panel-macos-arm64.zip
├── rooster-panel                 (패널 바이너리)
└── engine/
    ├── rooster                   (엔진 바이너리)
    ├── install.sh / uninstall.sh
    └── Info.plist, *.plist.template  (OS별로 다름 — rooster-arch-lifecycle 참조)
```

### CI 워크플로우

패널의 GitHub Actions 릴리스 워크플로우(`v*` 태그 트리거, 엔진의 [release.yml](https://github.com/align-seongjun/tool-rooster-engine/blob/main/.github/workflows/release.yml)과 동일한 3-OS 매트릭스 구조를 따름)가 각 OS 잡에서:

1. 패널을 `cargo build --release`로 빌드
2. `gh release download --repo align-seongjun/tool-rooster-engine <최신 태그> --pattern <해당 OS 자산 패턴>`으로 엔진 릴리스 자산을 받아 `engine/`에 압축 해제
3. 패널 바이너리 + `engine/` 디렉토리를 하나의 zip/tar.gz으로 묶어 패널 자신의 GitHub Release에 첨부

2단계는 기본 `GITHUB_TOKEN`(자신의 레포로 범위가 한정됨)으로는 private인 `tool-rooster-engine`의 Release를 못 읽으므로, 두 레포 모두에 read 권한이 있는 PAT를 패널 레포 시크릿(`ENGINE_REPO_PAT` 등)으로 등록해 사용한다.

### 엔진 미설치 감지 + 설치 트리거

- 패널은 기존 폴링 로직(`/status` 호출)이 실패하면 "엔진 연결 안 됨"으로 표시하던 것과 별개로, **설정 화면에 "엔진 설치" 버튼**을 추가한다.
- 버튼 클릭 시 자신의 실행 파일 경로(`current_exe()`) 기준 형제 디렉토리 `engine/`에서 OS에 맞는 설치 스크립트(`install.sh`/`install.ps1`)를 찾아 실행한다. 스크립트가 없으면(예: zip이 아니라 단일 바이너리만 따로 복사해 실행한 경우) 에러 메시지로 안내한다.
- 설치 스크립트의 표준출력/표준에러를 캡처해 성공/실패를 설정 화면에 그대로 노출한다 — 특히 macOS `install.sh`의 `/usr/local/bin/rooster` 심볼릭 링크 생성 단계는 `sudo`가 필요할 수 있는데, GUI 서브프로세스에는 대화형 터미널이 없어 비밀번호 프롬프트가 뜰 수 없다. 이 단계 실패는 핵심 목표(LaunchAgent 등록으로 엔진이 백그라운드에서 도는 것)에는 영향이 없으므로 **알려진 제약으로 남기고, 실패해도 나머지 설치는 계속 진행**하게 한다(엔진 `install.sh` 자체가 각 단계를 개별 실패 허용 구조로 이미 짜여 있음 — 필요 시 이 단계만 스크립트에서 무시 처리).

### 패널 자체 macOS 앱 설치 (FR-PANEL-024)

v0.1.0 macOS 실사([panel-plan-phase-4](panel-plan-phase-4) 완료 기준) 중 발견한 갭 — "엔진 설치" 버튼으로 엔진은 `~/Applications/Rooster.app`으로 제대로 설치되지만, 패널 자신은 압축을 푼 자리(예: `~/Downloads/rooster-panel-macos-arm64/`)에 그대로 남는다. 그 상태로 "로그인 시 자동 실행"을 켜면 LaunchAgent가 그 임시 경로를 그대로 가리키게 돼, 나중에 그 폴더를 지우면 자동 실행이 조용히 깨진다.

**결정(최종)**: 앱 내 "설치" 버튼으로 자기 자신을 Applications에 복사하는 방식을 먼저 구현했으나(panel_install 모듈), 사용자가 macOS 표준 dmg 드래그 설치(.app + Applications 심볼릭 링크 — 흔히 쓰는 그 설치 경험) 쪽을 원해 최종적으로는 **릴리스 패키징 단계에서 `.app` 번들 + dmg를 만드는 방식**으로 교체했다. 이러면 배포되는 유일한 경로가 항상 정식 설치(Applications로 드래그)뿐이라, "임시 위치에서 실행 중일 수 있다"는 전제 자체가 사라져서 자동 실행 경로 우선순위 같은 별도 처리도 필요 없어진다 — 앱 내 설치 버튼 관련 코드(panel_install 모듈)는 커밋했다가 되돌렸다.

- **릴리스 zip → dmg**: 패널의 macOS 릴리스 자산이 `.zip`에서 `.dmg`로 바뀐다. `release.yml`의 macOS 잡이 `RoosterPanel.app` 번들(`Contents/MacOS/rooster-panel`, `Contents/Info.plist`, `Contents/Resources/engine/`에 엔진 릴리스 자산 내장)을 구성한 뒤 `hdiutil create`로 그 옆에 `/Applications` 심볼릭 링크를 더해 dmg를 만든다.
- **`Info.plist`**: `packaging/macos/Info.plist` 정적 파일(엔진의 기존 관례와 동일한 패턴). `CFBundleIdentifier: io.github.align-seongjun.rooster-panel`(자동 실행 LaunchAgent 라벨과 동일한 이름 — [panel-arch-autostart](panel-arch-autostart) 참조), `LSUIElement: true`(Dock 아이콘 없음 — 트레이 상주 유틸리티의 표준 UX).
- **엔진 설치 스크립트 경로도 변경**: "엔진 설치" 버튼([FR-PANEL-023](panel-req-lifecycle))이 찾는 `engine/`이 더는 실행 파일의 형제 디렉토리가 아니라, macOS에서는 앱 번들 안 `Contents/Resources/engine/`이다(`current_exe()`의 `../Resources/engine`). Windows/Linux는 여전히 flat zip/tar.gz라 기존처럼 형제 디렉토리를 그대로 쓴다.
- Windows/Linux의 동등 기능(제대로 된 설치 경험)은 이번 범위 밖 — 아직 실기 확인이 안 된 플랫폼이라 macOS에서 패턴이 검증된 뒤 재검토한다.

## 제약사항

- 패널 릴리스는 같은 시점에 이미 존재하는 엔진 릴리스에 의존한다 — 엔진 릴리스가 없으면 패널 릴리스 빌드가 실패한다(순서: 엔진 태그·릴리스 → 패널 태그·릴리스).
- 두 레포 버전 호환성을 명시적으로 추적하지 않는다 — 항상 엔진의 "최신" 릴리스를 가져온다. 향후 엔진 API가 하위호환을 깨는 변경을 하게 되면 이 가정을 재검토해야 한다.
- 패널 자체 설치는 macOS만 다룬다 — Windows/Linux는 범위 밖(위 참조).

## 관련 ADR

- [ADR-008: 패널 릴리스에 엔진 릴리스 자산을 번들](008-panel-bundles-engine-release)
- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack)
