# Phase 10 — 엔진 embedding + 감독

**목표**: 패널 사용자가 `panel.exe`(또는 `RoosterPanel.app`)만 실행하면 되도록, 패널이 번들 `rooster-engine`을 attach-or-spawn으로 구동하고 자식 프로세스로 감독한다([ADR-013](013-panel-spawns-bundled-engine), [panel-arch-engine-supervision](panel-arch-engine-supervision), [FR-PANEL-023](panel-req-lifecycle)/[FR-PANEL-025](panel-req-lifecycle)/[FR-PANEL-028](panel-req-lifecycle), [FR-PANEL-040~043](panel-req-engine-control)).

동반 작업: `tool-rooster-engine`에 `--parent-pid <PID>` 플래그 추가(별도 이슈, 아래 "엔진 레포 동반 이슈").

---

## 초기화 순서 (`main.rs`)

기존: `main()` → 설정 로드 → 트레이 아이콘 생성 → 이벤트 루프.
변경 후, **트레이 아이콘 생성 전에** 엔진 확보 단계를 넣는다:

1. 단일 인스턴스 락 획득(이미 있으면 여기서 `main.rs`에 추가) — 실패 시 기존 인스턴스에 포커스 요청 후 종료
2. 설정 로드(`rooster.env` 파싱으로 포트 확인)
3. `engine::ensure()` — attach 판정 → 필요 시 spawn → readiness 대기 (아래 작업 항목 3)
4. 트레이 아이콘 생성 + 감독 스레드 시작
5. 이벤트 루프
6. 종료 경로(`UiAction::Quit`, 트레이 "종료"): 감독 스레드 정지 → `engine::teardown()` → 상태파일 삭제 → 프로세스 종료

`ensure()`가 실패해도(엔진을 못 띄움) 패널 UI는 뜬다 — "엔진 없음" 상태로. UI 기동을 엔진에 의존시키지 않는다.

## 모듈 의존 관계

```
main.rs
 └─ engine (신규 모듈)
     ├─ engine::locate      바이너리 경로 탐색 (플랫폼 분기)
     ├─ engine::probe       GET /status → Option<EngineInfo>
     ├─ engine::spawn       Command 구성 + Job Object(win) + 상태파일 쓰기
     ├─ engine::supervisor  wait/backoff/재기동, 감독 스레드
     ├─ engine::teardown    SIGTERM→SIGKILL(unix) / TerminateProcess(win), spawn한 것만
     └─ engine::state_file  {engine_pid, panel_pid, spawned_at} R/W + 고아 판정
 └─ api_client (기존)       probe 외 일반 API 호출은 그대로
 └─ ui (기존)               EngineStatus를 표시 (Phase 10 작업 6)
```

`engine` 모듈은 `api_client`에 의존하지 않는다(순환 방지) — `probe`는 자체 최소 HTTP GET만.

## 플랫폼 분기 지점

| 관심사 | macOS | Windows | Linux |
|--------|-------|---------|-------|
| 엔진 바이너리 위치 | `.app/Contents/MacOS/` 또는 `Resources/` (번들 안) | `rooster-panel.exe` 형제 | 실행 파일 형제 |
| spawn 시 콘솔 억제 | 불필요 | `CREATE_NO_WINDOW` | 불필요 |
| 부모 사망 시 자식 정리 | `--parent-pid`(엔진) + 상태파일만 | `--parent-pid` + 상태파일 + **Job Object `KILL_ON_JOB_CLOSE`** | `--parent-pid` + 상태파일 (`PR_SET_PDEATHSIG`는 선택) |
| teardown 시그널 | `SIGTERM`→(2s)→`SIGKILL` (`nix`) | `TerminateProcess` (`windows`) | `SIGTERM`→(2s)→`SIGKILL` (`nix`) |

공통 코드: attach/spawn 판정, backoff 정책, readiness 폴링, 상태파일 포맷, 고아 판정 로직. 플랫폼 코드는 `engine/platform/{macos,windows,linux}.rs`에 격리(패널 기존 `src/autostart/*` 패턴과 동일).

## 작업 항목 (task 단위 순차)

1. **단일 인스턴스 락** — `single_instance.rs`. macOS/Linux는 `$XDG_RUNTIME_DIR`(또는 데이터 디렉토리)의 lockfile + `flock`, Windows는 named mutex. 이미 켜진 인스턴스가 있으면 종료. (엔진 spawn 경합 방지의 전제)
2. **`engine::locate` + `engine::probe`** — 바이너리 경로 탐색(플랫폼 분기), `GET /status` 타임아웃 짧게. `EngineInfo{version, last_check, pid?}` 반환. 엔진 `/status`가 이미 주는 필드로 충분한지 확인하고, 부족하면 엔진 레포 이슈에 추가(버전·pid).
3. **`engine::state_file` + 고아 판정** — spawn 시 `{engine_pid, panel_pid, spawned_at}` 기록, 삭제. 시작 시 "포트에 엔진 있음 + 상태파일의 panel_pid 죽음 + engine_pid 일치" → 고아 → kill 후 진행. 불일치/파일 없음 → standalone으로 간주(불가침).
4. **`engine::spawn`** — `Command::new(engine_path).arg("run").arg("--parent-pid").arg(pid)`, stdout/stderr는 null, Windows는 Job Object에 배정 + `CREATE_NO_WINDOW`. spawn 후 `probe` readiness 폴링(타임아웃). bind 실패로 조기 종료 감지 시 attach로 폴백.
5. **`engine::supervisor`** — 감독 스레드: `child.wait()` → 의도된 종료면 끝, 크래시면 backoff 재기동(60초 5회 상한 → `EngineStatus::Failed`). `Arc<Mutex<EngineStatus>>`로 UI에 상태 공유.
6. **`engine::teardown`** — spawn한 자식만 SIGTERM→SIGKILL / TerminateProcess. `UiAction::Quit` 경로에 연결. attach였으면 아무것도 안 함.
7. **`ensure()` 조립 + `main.rs` 배선** — 위 초기화 순서대로. `engine_autostart` 모듈([Phase 8](panel-plan-phase-8))과 "엔진도 자동 실행" 체크박스([FR-PANEL-027](panel-req-lifecycle)) **제거**.
8. **UI: 엔진 상태/제어** — 설정/상태 탭에 `EngineStatus`(Running/Restarting/Failed/Attached/Spawned) 표시, 버전·마지막 체크·uptime, "엔진 재시작" 버튼(spawn 모드만 활성), Failed 시 "로그 열기"([Phase 11](panel-plan-phase-11) FR-PANEL-053와 겹치면 최소 버전만). 연결 모드(spawn/attach)와 버전 스큐 경고([FR-PANEL-043](panel-req-engine-control)).
9. **첫 실행 온보딩** — `onboarding.rs`. 최초 실행 마커 파일. 백그라운드 엔진/트레이 종료 시 알림 중단 안내 + 패널 자동 실행 제안. ([FR-PANEL-042](panel-req-engine-control))
10. **릴리스 패키징** — 패널 릴리스에 `rooster-engine` 바이너리를 (스크립트가 아니라) 바이너리로 번들. macOS는 `.app` 안에 포함. `packaging/` 및 릴리스 워크플로우 수정.

## 완료 기준

- 각 항목은 이슈로 미러링(`tool-rooster-panel`, 마일스톤 "Phase 10"), 개별 완료 기준은 이슈에 기록
- `cargo build`/`clippy`/`test` 클린(새 경고 0, 기존 테스트 통과 + 신규 유닛: 고아 판정 로직, backoff 정책, 상태파일 R/W)
- **골든 패스 (macOS release 빌드, 자동화 스크립트로 관찰)**: 엔진이 어디에도 없는 상태 → 패널 실행 → 번들 엔진 spawn → `/status` 응답 → 게임/숙제 등록 → `notify-before` 시점에 실제 OS 알림 수신 → 트레이 "종료" → 엔진 프로세스도 사라짐(`pgrep` 확인)
- **attach 경로**: standalone `rooster` 먼저 실행 → 패널 실행 → "attach" 표시, 패널 종료 후에도 standalone 엔진 계속 응답
- **고아 경로**: 패널을 `kill -9` → 자식 엔진이 `--parent-pid`로 self-exit(수초 내) 확인. Job Object(Windows)는 사용자 실기 확인으로 남김
- **감독**: 실행 중 엔진을 강제 종료 → 패널이 backoff 재기동, 상태가 Restarting→Running
- Windows/Linux는 코드 리뷰 + 최소 빌드까지, 실기 확인은 사용자에게

## 엔진 레포 동반 이슈 (`tool-rooster-engine`)

- `--parent-pid <PID>` 플래그: 값이 주어지면 주기적으로(예: 2s) 해당 PID 생존 확인(`kill(pid,0)` / `OpenProcess`), 사라지면 graceful shutdown 경로로 self-exit. 플래그 없으면 기존 동작 완전 동일.
- `/status` 응답에 `version` 필드가 없으면 추가(패널의 버전 스큐 경고에 필요).
- [ADR-005](005-lifecycle-os-native)/[ADR-012](012-service-scripts-three-axis)의 standalone 경로·스크립트는 손대지 않는다.

## 범위 밖 (Phase 11 / 그 이후)

- `rooster.env` 편집 UI, 내보내기/가져오기, 게임·숙제 편집·삭제·이력, 완전한 진단 화면 → [Phase 11](panel-plan-phase-11)
- 자동 업데이트, 알림 튜닝 → 미정
- 설치 마법사(NSIS/MSI/.pkg) 자체의 형태 → 별도 스코프. Phase 10은 "마법사가 배치한 뒤" 동작만 다룬다
- `POST /shutdown` graceful teardown(L2) → WAL로 충분, 필요성 관측 시 재검토
