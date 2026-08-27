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

### FR-PANEL-023: 엔진 바이너리 번들 (패널이 직접 구동)
- **우선순위**: P1
- **설명**: 패널 릴리스 자산 하나만 받으면 엔진도 같이 들어와야 한다. 패널 릴리스에 `rooster-engine` 바이너리를 함께 담고, **패널이 이 바이너리를 자식 프로세스로 직접 구동한다** — 설치 스크립트를 실행하지도, 폴더를 열어 안내하지도 않는다([ADR-013](013-panel-spawns-bundled-engine)). 초기에는 "엔진 설치" 버튼 → 이후 "사용자가 `engine/install.sh` 직접 실행"으로 바뀌었으나, 둘 다 사용자가 "엔진"과 별도 설치 단계를 인지해야 했다. 이제 패널 사용자 경로에서 엔진 설치 스크립트/서비스 등록은 쓰이지 않는다. 구동/감독 상세는 [panel-arch-engine-supervision](panel-arch-engine-supervision) 참조.
- **수용 기준**: 엔진이 어디에도 설치돼 있지 않은 환경에서 패널 릴리스 자산만 받아 패널을 실행 → 패널이 번들 엔진을 spawn하고, `/status`가 응답한 뒤 패널 UI가 정상 상태로 표시되는 것까지 확인한다. 사용자가 터미널을 열거나 스크립트를 실행하는 단계가 없어야 한다.
- **비고**: standalone `rooster`를 따로 받는 CLI 사용자를 위한 엔진 zip 별도 배포(위키 릴리스 미러)는 유지된다 — 그 경로는 [ADR-005](005-lifecycle-os-native)/[ADR-012](012-service-scripts-three-axis)의 설치 스크립트를 그대로 쓴다.

### FR-PANEL-024: 패널 자체 macOS 앱 설치
- **우선순위**: P2
- **설명**: v0.1.0 macOS 실사 중 발견 — 엔진은 설치 스크립트로 `.app`으로 설치되지만 패널 자신은 압축을 푼 임시 위치에 그대로 남는다. 앱 내 "설치" 버튼(자기 자신을 Applications로 복사)을 먼저 구현했으나, macOS 표준 dmg 드래그 설치(.app + Applications 심볼릭 링크) 쪽으로 최종 교체 — 릴리스 패키징 단계에서 `.app` 번들 + dmg를 만들어, 배포되는 유일한 경로가 항상 정식 설치뿐이게 한다. macOS만 다룬다(Windows/Linux는 범위 밖). 상세는 [panel-arch-bundled-install](panel-arch-bundled-install) 참조.
- **수용 기준**: `v*` 태그 릴리스 시 macOS 자산이 `.dmg`로 생성되고, 그 안에 `RoosterPanel.app` + `Applications` 심볼릭 링크 + `engine/`(엔진 릴리스 자산, `.app` 밖)이 나란히 있는지 확인. `RoosterPanel.app`을 Applications로 드래그해 실행한 뒤 정상 동작하는지 확인.
- **알려진 제약**: 브라우저로 다운로드하면 macOS quarantine 때문에 Gatekeeper가 "손상되었습니다"로 막고 우회 옵션도 안 뜬다(ad-hoc 서명으로도 못 풂 — 실측 확인, 유료 Developer ID 서명+공증만이 확실한 해법). 본인 전용 배포라 CLI(`gh release download`)로 받는 것으로 회피한다(INSTALL.md 참조) — 이 문제는 유닉스 실행파일(zip)이 아니라 `.app`으로 인식될 때만 발생한다(Finder의 `LSOpenURLsWithRole` 실행 경로에서만 Gatekeeper 전체 검사가 걸리고, 터미널에서 직접 실행하는 경로는 우회됨을 확인).

### FR-PANEL-025: 트레이 우클릭 종료 메뉴
- **우선순위**: P1
- **설명**: 트레이 아이콘 우클릭 메뉴에 "종료" 항목을 둔다 — v0.1.0까지는 프로세스를 완전히 끌 방법이 없었다(외부에서 강제 종료하는 것 말고는). 좌클릭은 기존처럼 상태 창을 여는 용도로 유지한다. **종료 시 패널이 spawn한 번들 엔진도 함께 내린다**([ADR-013](013-panel-spawns-bundled-engine)) — attach한 엔진(사용자의 standalone)은 건드리지 않는다.
- **수용 기준**: 우클릭 시 "종료" 메뉴가 뜨고 클릭하면 패널 프로세스가 완전히 종료됨을 확인. 패널이 엔진을 spawn한 상태였다면 그 엔진 프로세스도 함께 사라지는지 확인. 반대로 standalone 엔진이 떠 있어 패널이 attach만 했던 경우, 패널 종료 후에도 그 엔진은 계속 응답하는지 확인. 좌클릭은 기존 동작(상태 창 열기)이 그대로인지 확인.

### FR-PANEL-026: Windows 설치 스크립트
- **우선순위**: P2
- **설명**: Windows에는 macOS의 dmg 드래그 설치 같은 관례가 없어 `packaging/windows/install.ps1`을 대화형 스크립트로 제공한다 — 설치 경로(기본값 `%LOCALAPPDATA%\RoosterPanel`, Program Files는 관리자 권한이 필요해 제외), 자동 실행 등록 여부, 바탕화면 바로가기 생성 여부를 순서대로 묻는다. 자동 실행은 패널 앱 설정의 체크박스와 같은 레지스트리 키를 써서 양쪽이 항상 일관된다. 짝인 `uninstall.ps1`도 제공.
- **수용 기준**: Windows 실기에서 스크립트를 실행해 설치 경로 지정(기본값 포함)/자동 실행 등록/바탕화면 바로가기가 각각 의도대로 동작하는지 확인(개발 환경이 macOS라 로컬 검증은 스크립트 리뷰까지만). **바탕화면 바로가기 생성은 Windows 실기로 확인됨(2026-08-26)** — 설치 경로 지정(기본값 외 커스텀 경로)은 아직 미확인.

### FR-PANEL-027: 엔진 자동 실행 등록/해제 — 폐기 ([ADR-013](013-panel-spawns-bundled-engine))
- **상태**: 폐기. Phase 8에서 구현됐으나([ADR-010](010-panel-manages-engine-autostart)), ADR-013에서 엔진 생명주기 = 패널 생명주기가 되면서 별도 "엔진 자동 실행" 체크박스와 `src/engine_autostart/*` 모듈이 불필요해졌다. 패널 사용자는 패널 자신의 자동 실행([FR-PANEL-021](panel-req-lifecycle)) 하나만 켜면 로그인 시 패널 → 자식 엔진 순으로 함께 뜬다. standalone 엔진의 자동 실행은 [ADR-012](012-service-scripts-three-axis)의 `enable-autostart` 스크립트가 담당한다(CLI 사용자 경로).

### FR-PANEL-028: `panel.exe`만 실행하면 완결
- **우선순위**: P0
- **설명**: 설치 마법사로 패널을 설치한 뒤 사용자가 해야 하는 일은 `panel.exe`(또는 `RoosterPanel.app`) 실행뿐이다. 엔진 설치, 서비스 등록, 터미널 명령, 별도 체크박스 조작 없이 스케줄 등록·마감 알림·상태 열람이 전부 동작해야 한다. 패널이 번들 엔진을 자식 프로세스로 구동하고 감독한다([ADR-013](013-panel-spawns-bundled-engine), [panel-arch-engine-supervision](panel-arch-engine-supervision)).
- **수용 기준**: 엔진이 설치·실행돼 있지 않은 깨끗한 환경에서 (1) 마법사로 패널 설치 (2) 패널 실행 (3) 게임/숙제 등록 (4) 마감 임박 알림 수신까지, 사용자가 패널 UI 밖으로 나가는 조작 없이 완료된다. 패널을 트레이에서 "종료"하면 패널이 spawn했던 엔진도 함께 종료된다.

## 제약사항

- [engine의 rooster-req-platform](rooster-req-platform)과 달리, 이 프로젝트는 "3개 OS 동일 동작"을 약속하지 않는다 — Ubuntu는 처음부터 best-effort로 명시한다.
- 배포는 본인 전용으로 범위를 좁힌다 — private 레포 그대로, GitHub 인증된 본인만 릴리스 자산을 받는다([panel-plan-phase-4](panel-plan-phase-4) 참조). 제3자 배포는 범위 밖.

## 관련 ADR

- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack)
- [ADR-008: 패널 릴리스에 엔진 릴리스 자산을 번들](008-panel-bundles-engine-release) — 소비 방식이 ADR-013으로 개정
- [ADR-010: 패널이 엔진의 로그인 시 자동 실행 등록을 대신 관리](010-panel-manages-engine-autostart) — ADR-013으로 폐기
- [ADR-013: 패널이 번들 엔진을 자식 프로세스로 구동](013-panel-spawns-bundled-engine)
