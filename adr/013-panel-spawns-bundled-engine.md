# ADR-013: 패널이 번들 엔진을 자식 프로세스로 구동 (ADR-007·008·010 개정)

- **상태**: Accepted
- **일자**: 2026-08-28

## 배경

Rooster는 두 갈래의 사용자를 가정한다.

- **저메모리 / CLI 사용자**: 단순 스케줄링 + 알림만 필요하다. 터미널(`rooster`)만 설치하면 충분하고, 트레이 GUI가 상주하는 것 자체를 원하지 않는다.
- **패널 사용자**: 기본적으로 눈으로 보는 것을 원한다. 이들에게는 GUI가 1차 표면이고, "엔진"이라는 개념을 마주칠 일이 없어야 한다.

그런데 지금까지 패널 사용자는 (1) 패널을 설치하고 (2) 별도로 엔진 설치 스크립트(`engine/install.sh` / `install.ps1`)를 **직접** 실행하는 이중 작업을 해야 했다([FR-PANEL-023](panel-req-lifecycle)). [ADR-008](008-panel-bundles-engine-release)이 "패널 릴리스에 엔진 자산을 번들"해서 다운로드는 한 번으로 줄였지만, 설치 행위 자체는 여전히 두 번이다. 처음에는 설정 화면의 "엔진 설치" 버튼이 이를 대신했으나, macOS `.app` 내부에 엔진 자산이 숨겨지는 문제로 그 버튼도 제거되고 "사용자가 직접 스크립트 실행"으로 회귀한 상태였다.

또 [ADR-010](010-panel-manages-engine-autostart)에 따라 패널은 엔진의 로그인 자동 실행을 **별도 OS 서비스로** 등록/해제하는 메커니즘(`src/engine_autostart/*`, [FR-PANEL-027](panel-req-lifecycle))을 갖고 있다. 패널 사용자 입장에서는 "패널 자동 실행"과 "엔진 자동 실행" 두 개의 체크박스가 따로 있는 셈이다.

목표: 설치 마법사로 패널을 설치하고 나면 **`panel.exe`(또는 `RoosterPanel.app`)만 실행하면 전부 동작**하는 것. 엔진은 패널이 데리고 다니는 배관이어야 한다.

## 검토한 대안

- **A. 현행 유지 + "엔진 설치" 버튼 부활**: 버튼을 다시 눈에 띄게 만들어 클릭 한 번으로 `install.sh`를 실행. 여전히 (a) 사용자가 "엔진"이라는 개념과 별도 설치 단계를 인지해야 하고, (b) OS 서비스 매니저에 LaunchAgent/Task를 심어 패널을 지워도 남는다. "패널만 실행하면 됨"이 안 된다.
- **B. 컴파일 타임에 엔진을 `include_bytes!`로 임베드**: [ADR-008](008-panel-bundles-engine-release) 검토 당시 기각된 것과 같은 이유 — 패널 빌드 시점에 같은 OS용 엔진 바이너리가 필요하고, 릴리스 주기가 강하게 묶인다. 자식 프로세스로 exec하는 데는 바이너리가 파일로 옆에 있기만 하면 되므로 임베드까지 갈 이유가 없다.
- **C. 패널이 엔진을 detached(비자식) 프로세스로 "nudge"만**: 포트에 엔진이 없으면 띄우되 자식으로 두지 않는다. 감독/teardown 코드가 아예 없어 단순하지만 — 패널을 종료해도 엔진이 남고, 크래시 복구도 부팅 시 자동 기동도 아무도 안 한다. "패널 종료 시 엔진도 같이 종료"라는 요구와 배치돼 기각.
- **D. 패널이 엔진을 자식 프로세스로 구동 + 감독** (채택)

## 결정

**패널이 번들된 엔진 바이너리를 자식 프로세스로 spawn하고 그 생명주기를 감독한다.**

1. **번들 구조**: 패널 패키지가 `rooster-engine` 바이너리를 자신과 함께 담는다. 설치 마법사(dmg 드래그 / `install.ps1` / Linux 설치)가 이 구조를 그대로 설치 위치에 배치한다. macOS는 알림 발신자 아이덴티티를 위해 엔진을 `RoosterPanel.app` **번들 안**(`Contents/MacOS/` 또는 `Contents/Resources/`)에 둔다.

2. **attach vs spawn**: 패널은 시작 시 API 고정 포트([ADR-004](004-local-http-api))에 `/status`를 던진다.
   - 응답이 있으면 → 이미 떠 있는 엔진에 **attach**(사용자가 따로 설치한 standalone 엔진일 수 있다). 패널은 이 엔진을 자기 것으로 취급하지 않는다.
   - 응답이 없으면 → 번들 엔진(`rooster-engine run`)을 **자식 프로세스로 spawn**.

3. **감독**: spawn한 경우에만 패널이 감독한다.
   - 비정상 종료(exit ≠ 0) 시 exponential backoff로 재기동, 60초 내 5회 실패하면 포기하고 UI에 "엔진을 시작할 수 없습니다"를 표시한다.
   - "패널이 요청한 종료"와 "크래시"를 구분해 전자면 재기동하지 않는다.
   - spawn 직후 `/status`가 200을 줄 때까지 폴링(readiness)한 뒤에야 UI가 데이터를 로드한다.
   - spawn 시도했으나 포트 bind에 실패하면(standalone 엔진 autostart와의 레이스) 재기동 루프 대신 attach 모드로 전환한다.

4. **teardown**: 패널 종료(트레이 우클릭 "종료", [FR-PANEL-025](panel-req-lifecycle)) 시 **자신이 spawn한 엔진만** 함께 종료한다. attach한 엔진은 건드리지 않는다("내가 띄운 것만 내가 내린다"). SQLite WAL([ADR-003](003-storage-sqlite))이 강제 종료를 안전하게 만들어주므로 v1에서는 graceful shutdown용 `POST /shutdown` 엔드포인트를 두지 않고, Unix는 SIGTERM→(타임아웃)→SIGKILL, Windows는 `TerminateProcess`로 내린다.

5. **DB 공유**: 번들 엔진은 standalone 엔진과 **같은** DB(OS 데이터 디렉토리의 `rooster.db`)를 쓴다 — 별도 설정을 넘기지 않고 엔진 기본값·`rooster.env`에 맡긴다. CLI로 넣은 데이터가 패널에서 그대로 보이고 그 반대도 성립한다. **엔진 프로세스는 시스템에 동시 하나만** 존재한다(2번의 attach 규칙이 이를 보장). CLI/패널/웹은 모두 HTTP 클라이언트라 DB에 직접 붙지 않으므로, 하나의 엔진이 모든 쓰기를 직렬화한다.

6. **엔진 협조 (L1)**: 엔진에 `--parent-pid <PID>` 플래그를 추가한다. 이 값이 주어지면 엔진은 해당 PID의 생존을 주기적으로 확인하고, 사라지면 스스로 종료한다. 패널이 크래시로 정상 teardown을 못 하고 사라진 경우(전원 차단, `kill -9`)에도 자식 엔진이 고아로 남지 않게 하는 크로스플랫폼 안전장치다. `POST /shutdown`·`/status` 확장(L2)은 이번 범위에서 제외한다.

7. **자동 실행 통합**: 패널의 "엔진도 로그인 시 자동 실행" 체크박스([FR-PANEL-027](panel-req-lifecycle))와 `src/engine_autostart/*` 모듈을 **제거**한다. 엔진 생명주기 = 패널 생명주기이므로, 패널 자신의 자동 실행 체크박스([FR-PANEL-021](panel-req-lifecycle)) 하나만 있으면 된다. 로그인 → 패널 트레이 프로세스 기동 → 자식 엔진 기동 → 알림 동작으로 이어진다.

## 동작 방식

### 고아(orphan) 처리 — 3중 방어

패널이 정상 종료하지 못하고 사라졌을 때 자식 엔진이 남는 문제를:

1. **`--parent-pid` self-exit** (위 6번) — 모든 플랫폼 공통, 엔진이 협조.
2. **패널 상태파일** — spawn할 때 `{engine_pid, panel_pid, spawned_at}`를 파일로 남긴다. 다음 실행 시 포트에 엔진이 있으면 이 파일과 대조해 "죽은 패널이 띄운 고아"인지 "사용자의 standalone"인지 판정하고, 고아면 정리(kill) 후 새로 spawn하거나 그대로 입양한다.
3. **Windows Job Object** — 자식을 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` Job에 넣어, 패널 프로세스가 죽으면 OS가 자식을 자동으로 정리한다.

### 알림이 패널에 의존하지 않는가

[ADR-007](007-panel-companion-stack)의 "GUI가 안 열려 있어도 안 놓친다"는 원칙은 **창(window)**에 대한 것이지 프로세스에 대한 것이 아니다. 패널은 창을 파괴해도 트레이 아이콘 프로세스로 상주하므로([panel-arch-window-lifecycle](panel-arch-window-lifecycle)), 그 프로세스의 자식인 엔진도 창과 무관하게 계속 돈다. 트레이에서 **명시적으로 "종료"** 했을 때만 알림이 멈추는데, 이는 "내가 Rooster를 껐다"는 사용자의 의도와 일치하는 동작이다. 알림 없이 상주도 원치 않는 사용자는 여전히 standalone `rooster`를 쓴다.

### 단일 인스턴스

패널은 단일 인스턴스로 강제한다(트레이 앱의 표준 동작이기도 하다) — 두 패널이 각자 엔진을 spawn하려는 상황을 원천 차단한다.

## 결과

- **CLI는 패널이 떠 있을 때만 동작**한다(공유 DB의 그 엔진에 붙으므로). CLI를 상시 쓰는 사용자는 standalone `rooster` 설치를 유지한다. 위키 릴리스 미러가 엔진 zip을 별도 자산으로 싣는 것([carrier repo 미러](../CLAUDE.md), devel0624 케이스)은 그대로 유지된다.
- **버전 스큐**: attach한 엔진이 번들 엔진보다 구버전일 수 있다(사용자의 오래된 standalone). 패널은 그 엔진을 올릴 권한이 없으므로 UI에 경고만 표시한다("연결된 엔진 vY, 이 패널은 vX 기대").
- **엔진 레포 변경**: `--parent-pid` 플래그 하나가 `tool-rooster-engine`에 추가된다. [ADR-005](005-lifecycle-os-native)("엔진은 생명주기를 OS 매니저에 위임")·[ADR-012](012-service-scripts-three-axis)의 standalone 3축 스크립트는 그대로 유효하다 — 이 플래그는 "패널이 감독할 때"만 쓰이는 협조 훅이고, standalone 설치·서비스 등록 경로는 아무것도 바뀌지 않는다.
- **개정되는 결정들**:
  - [ADR-007](007-panel-companion-stack): "알림은 launchd/systemd/작업 스케줄러 상주 엔진이 전담" → "패널이 감독하는 자식 엔진이 담당"(트레이 프로세스가 상주하므로 원칙 자체는 유지).
  - [ADR-008](008-panel-bundles-engine-release): "번들"은 유지하되 소비 방식이 "`install.sh` 실행"에서 "중첩 바이너리 직접 exec"로 바뀐다. 설치 스크립트 기반 엔진 설치는 패널 경로에서 사라진다.
  - [ADR-010](010-panel-manages-engine-autostart): 패널의 별도 `engine_autostart` 등록 메커니즘을 폐기. [ADR-012](012-service-scripts-three-axis)가 남긴 후속 작업([`tool-rooster-panel` #81](012-service-scripts-three-axis) — 패널을 register/enable 2단계로 맞추기)은 불필요해진다.
- **파생 기능** — 패널이 특정 사용자 부류의 유일한 표면이 되므로, 지금까지 CLI/스크립트에만 있던 능력을 패널이 흡수한다. 상세는 [panel-req-engine-control](panel-req-engine-control)(엔진 상태/제어·온보딩·연결 표시)·[panel-req-management](panel-req-management)(설정 편집·내보내기·전체 CRUD·진단) 참조. 자동 업데이트와 알림 튜닝은 이번 범위 밖.
- **설치 마법사**(NSIS/MSI/.pkg) 자체의 형태는 별도 스코프로 둔다 — 이 ADR은 "마법사가 무엇을 배치하고, 그 뒤 패널이 엔진을 어떻게 다루는가"만 정한다.

## 관련 문서

- [ADR-004: 엔진-클라이언트 통신 로컬 HTTP API 채택](004-local-http-api) — attach/spawn 판정이 이 고정 포트 `/status`에 의존
- [ADR-005: 엔진 생명주기 OS 네이티브 서비스 매니저 위임](005-lifecycle-os-native) — standalone 경로는 불변, 패널 감독 경로가 추가됨
- [ADR-007: GUI 패널 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack) — 알림 담당 주체 항목이 개정됨
- [ADR-008: 패널 릴리스에 엔진 릴리스 자산을 번들](008-panel-bundles-engine-release) — 번들 소비 방식이 개정됨
- [ADR-010: 패널이 엔진의 로그인 시 자동 실행 등록을 대신 관리](010-panel-manages-engine-autostart) — 메커니즘이 폐기됨
- [panel-arch-engine-supervision](panel-arch-engine-supervision) — 자식 프로세스 구동/감독/teardown 구현 상세
- [rooster-arch-lifecycle](rooster-arch-lifecycle) — 엔진 생명주기(standalone vs 패널 감독)
