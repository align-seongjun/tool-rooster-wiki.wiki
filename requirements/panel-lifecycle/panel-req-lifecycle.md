# 트레이 상주 / 자동 실행 / 플랫폼

## 개요

이 프로그램의 존재 이유는 "가볍게 상주하며 필요할 때만 보여주는 것"이다 — 극단적으로 낮은 유휴 메모리 사용량이 다른 어떤 기능보다 우선하는 비기능 요구사항이다.

## 기능 요구사항

### FR-PANEL-020: 트레이 상주 및 창 생명주기
- **우선순위**: P0
- **설명**: 창을 닫으면 숨기는 게 아니라 실제로 파괴하고, 트레이 아이콘 프로세스만 유휴 상태로 남긴다. 창은 트레이 아이콘 클릭 등으로 다시 열 때만 새로 생성한다.
- **수용 기준**: **최초 유휴(창을 한 번도 안 연 상태)**가 활성 상태보다 뚜렷하게 낮아야 한다 — macOS release 빌드 실측(2026-08-14)으로 유휴 73MB vs 활성 215MB 확인. `ps` 기준 RSS는 닫아도 215MB 근처를 유지하지만(macOS 할당자가 페이지를 반납하지 않을 뿐), macOS `leaks` 도구로 직접 확인한 결과 닫은 뒤 실제 도달 가능한 힙은 21.75MB, **실제 누수는 0바이트**(`0 leaks for 0 total leaked bytes`)로 코드 레벨의 파괴 정책은 정확히 동작한다. 상세는 [panel-arch-window-lifecycle](panel-arch-window-lifecycle) 참조.

### FR-PANEL-021: 로그인 시 자동 실행
- **우선순위**: P1
- **설명**: 사용자는 앱 설정 화면의 체크박스로 로그인 시 자동 실행 여부를 켜고 끌 수 있다. 등록/해제 로직은 앱 바이너리 자체가 담당한다(엔진처럼 별도 설치 스크립트에 위임하지 않는다).
- **수용 기준**: 체크박스를 켜고 재로그인하면 트레이 앱이 자동으로 뜬다. 끄면 재로그인해도 안 뜬다.

### FR-PANEL-022: 지원 플랫폼 범위
- **우선순위**: P0(Windows/macOS), P2(Ubuntu)
- **설명**: Windows와 macOS를 주력으로 지원한다. Ubuntu는 데스크톱 환경별 트레이 아이콘 지원 편차 때문에 best-effort로만 지원한다 — 표준 절차로 구현하되 모든 데스크톱 환경에서의 동작을 보장하지 않는다.
- **수용 기준**: Windows/macOS에서 트레이 아이콘과 창이 정상 동작. Ubuntu(GNOME 기본)에서는 최소한 빌드/실행까지는 확인하되, 트레이 아이콘이 안 보이는 경우는 알려진 제약으로 남긴다.

### FR-PANEL-023: 엔진 번들 설치
- **우선순위**: P1
- **설명**: 패널 릴리스 자산 하나만 받아도 엔진까지 설치할 수 있어야 한다. 패널 릴리스에 엔진 릴리스 자산을 함께 담고, 설정 화면의 "엔진 설치" 버튼으로 번들된 설치 스크립트를 실행한다(엔진 자체의 설치 로직을 재구현하지 않고 그대로 재사용). 상세는 [panel-arch-bundled-install](panel-arch-bundled-install) 참조.
- **수용 기준**: 엔진이 설치돼 있지 않은 환경에서 패널 릴리스 zip만 받아 압축을 풀고 실행한 뒤, "엔진 설치" 버튼을 눌러 엔진이 실제로 설치·기동되고(`/status` 응답) 패널이 그 상태를 정상 표시하는 것까지 확인한다.

### FR-PANEL-024: 패널 자체 macOS 앱 설치
- **우선순위**: P2
- **설명**: v0.1.0 macOS 실사 중 발견 — 엔진은 "엔진 설치" 버튼으로 `.app`으로 설치되지만 패널 자신은 압축을 푼 임시 위치에 그대로 남는다. 앱 내 "설치" 버튼(자기 자신을 Applications로 복사)을 먼저 구현했으나, macOS 표준 dmg 드래그 설치(.app + Applications 심볼릭 링크) 쪽으로 최종 교체 — 릴리스 패키징 단계에서 `.app` 번들 + dmg를 만들어, 배포되는 유일한 경로가 항상 정식 설치뿐이게 한다. macOS만 다룬다(Windows/Linux는 범위 밖). 상세는 [panel-arch-bundled-install](panel-arch-bundled-install) 참조.
- **수용 기준**: `v*` 태그 릴리스 시 macOS 자산이 `.dmg`로 생성되고, 그 안에 `RoosterPanel.app` + `Applications` 심볼릭 링크가 나란히 있는지 확인. dmg에서 `RoosterPanel.app`을 Applications로 드래그해 실행한 뒤 "엔진 설치" 버튼이 번들된(`Contents/Resources/engine/`) 엔진 자산으로 정상 동작하는지 확인.

## 제약사항

- [engine의 rooster-req-platform](rooster-req-platform)과 달리, 이 프로젝트는 "3개 OS 동일 동작"을 약속하지 않는다 — Ubuntu는 처음부터 best-effort로 명시한다.
- 배포는 본인 전용으로 범위를 좁힌다 — private 레포 그대로, GitHub 인증된 본인만 릴리스 자산을 받는다([panel-plan-phase-4](panel-plan-phase-4) 참조). 제3자 배포는 범위 밖.

## 관련 ADR

- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack)
- [ADR-008: 패널 릴리스에 엔진 릴리스 자산을 번들](008-panel-bundles-engine-release)
