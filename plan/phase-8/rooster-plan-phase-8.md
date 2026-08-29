# Phase 8 — 엔진 운영성 강화

> 최초 작성일: 2026-08-29

**목표**: 엔진을 "떠 있는지 사람이 눈으로 확인"하던 수준에서, 프로그램·스크립트가 상태를 판정하고 문제를 빠르게 진단할 수 있는 수준으로 끌어올린다. 계획된 Phase 없이 2026-08-27에 백로그로 쌓아둔 이슈 4건(#71~#74)을 하나의 Phase로 묶어 처리한다.

이 Phase는 사용자에게 새 화면·워크플로우를 추가하지 않는다 — 전부 운영성(operability)·관측성(observability) 개선이라 P0는 없다. 그중 #71은 devel0624 제보(#43·#46, 알림 경로 문제) 지원 비용을 직접 줄여주므로 먼저 처리한다.

---

## 배경 (이슈별)

| 이슈 | 문제 | 이 Phase의 해결 |
|------|------|----------------|
| [#71](https://github.com/align-seongjun/tool-rooster-engine/issues/71) | 알림 경로 문제를 지원할 때 실제 숙제를 임박 상태로 만들어야만 알림이 나가 재현이 번거롭다 | `rooster notify-test` — 스케줄러·HTTP를 우회해 `notify::send`를 바로 호출, 샘플 토스트 1발 |
| [#72](https://github.com/align-seongjun/tool-rooster-engine/issues/72) | 패널이 "엔진 연결됨"을 `/status`로 폴링하는데 `/status`는 매 호출 DB 쿼리를 돈다 | `GET /healthz` — DB 미접근, `200 + { uptime_seconds }`만 |
| [#73](https://github.com/align-seongjun/tool-rooster-engine/issues/73) | `rooster status`는 사람용 텍스트만 출력하고 종료 코드가 항상 0이라 크론·모니터링이 상태를 프로그램적으로 판정 불가 | `status --json` + 종료 코드 `0`/`1`(stale)/`2`(연결 불가) |
| [#74](https://github.com/align-seongjun/tool-rooster-engine/issues/74) | 같은 포트로 `rooster run`을 두 번 띄우면 두 번째가 `"서버 실행 실패: ..."`로만 찍혀 원인 파악이 어렵다 (패널엔 단일 인스턴스 락이 있으나 엔진엔 없음) | `rooster.pid` 기반 단일 인스턴스 가드 — 명확한 메시지 + 비영점 종료 |

---

## 작업 항목 (독립 커밋 단위, 난이도 순)

### Task 1 — `rooster notify-test` (#71)

**파일**: `src/notify.rs`, `src/main.rs`

- `notify.rs`: 저수준 헬퍼 `pub async fn send_raw(summary: String, body: String) -> Result<(), notify_rust::error::Error>`를 분리한다 — `spawn_blocking` + `ensure_macos_application_identity()` + Windows `app_id`/`sound_name` 설정은 여기로 모으고, 기존 `send(game, task_names)`는 summary/body만 조립해 `send_raw`를 호출하도록 리팩터링(동작 변화 없음).
- `main.rs`: `Commands::NotifyTest { game: Option<String>, title: Option<String> }` 서브커맨드 추가.
  - 엔진 상주 여부·HTTP와 무관하게 CLI에서 `notify::send_raw`를 직접 호출한다.
  - 인자 조립은 순수 헬퍼 `fn notify_test_text(game: Option<&str>, title: Option<&str>) -> (String, String)`로 분리한다: `game` 생략 시 summary `"Rooster 알림 테스트"`, 지정 시 `"[{game}] 알림 테스트"`. `title` 생략 시 body `"알림이 정상적으로 전달되면 설정이 올바른 것입니다."`.
  - 성공: `println!`로 `알림을 보냈습니다 (백엔드: notify-rust / {OS})` 형태의 결과 줄. 실패: `eprintln!`로 사람이 읽을 수 있는 에러 + `std::process::exit(1)`.

**테스트**: `notify_test_text`의 4개 분기(game/title 각각 유무). `notify::send_raw` 자체는 CI에서 실제 토스트를 띄우면 안 되므로 단위 테스트하지 않는다(기존 `send`도 무테스트) — 실기 확인으로 커버.

### Task 2 — `GET /healthz` (#72)

**파일**: `src/api/status.rs`, `src/api/mod.rs`(라우트 병합 지점 확인만)

- `status.rs`의 `routes()`에 `.route("/healthz", get(healthz))` 추가.
- `healthz` 핸들러: `State<AppState>`에서 `started_at`만 읽어 `PrettyJson(HealthzBody { uptime_seconds })` 반환. **DB 락을 잡지 않는다** — `state.db`를 참조하지 않는 것으로 보장.
- `/status`는 그대로 유지(진단용 — 마지막 스케줄 체크 시각 등).

**테스트**: `healthz_returns_uptime_ok` — `oneshot(GET /healthz)` → `200`, 바디에 `uptime_seconds` 존재. "DB 미접근" 성질은 핸들러가 `state.db`를 안 건드리는 것으로 코드 리뷰에서 확인.

**범위 밖**: 패널의 연결 확인 폴링을 `/healthz`로 전환하는 것은 패널 레포 후속 이슈(별도).

### Task 3 — `rooster status --json` + 종료 코드 (#73)

**파일**: `src/main.rs`, `src/client.rs`

- `client.rs`: `StatusView`에 `#[derive(Serialize)]` 추가(현재 `Deserialize`만) + 서버가 이미 보내는 `version: String`, `pid: u32` 필드 추가(현재 클라이언트 구조체에 누락 — `/status` passthrough를 완전하게).
- `main.rs`:
  - `Commands::Status`에 `#[arg(long)] json: bool` 추가.
  - 종료 코드 판정을 순수 함수로 분리한다:
    ```
    enum StatusHealth { Healthy, Stale }   // Unreachable은 body를 못 받은 시점에 이미 확정
    fn classify_health(
        last_check: Option<NaiveDateTime>,
        uptime: Duration,
        now: NaiveDateTime,
        stale_threshold: Duration,
    ) -> StatusHealth
    ```
    - `last_check`가 `Some`이고 `now - last_check > stale_threshold` → `Stale`
    - `last_check`가 `None`이고 `uptime > stale_threshold` → `Stale` (엔진이 한참 떠 있는데 tick이 한 번도 없음)
    - 그 외 → `Healthy`
  - `stale_threshold = config::resolve_check_interval() * 3` (스케줄 체크 주기의 3배 — CLI는 엔진과 같은 env/`rooster.env`를 읽으므로 동일 값).
  - 흐름:
    - `client::status()` → `Err(ConnectionFailed)` 또는 그 외 에러 → `eprintln!` + `exit(2)`
    - `Ok(s)` → `--json`이면 `serde_json::to_string_pretty(&s)` 출력, 아니면 기존 사람용 출력
    - 이어서 `classify_health(...)` → `Healthy`면 `exit(0)`, `Stale`이면 (JSON/텍스트 출력은 이미 한 뒤) `exit(1)`
  - `--json`이어도 stale/unreachable이면 출력 후 해당 코드로 종료 — 모니터링이 코드와 본문을 둘 다 얻는다.

**테스트**: `classify_health`의 경계 3케이스(`Some` fresh/stale, `None` + 짧은/긴 uptime). 종료 코드 매핑은 자명해 통합 테스트 생략.

### Task 4 — 단일 인스턴스 가드 + PID 파일 (#74)

**파일**: `src/pidfile.rs`(신규), `src/main.rs`, `Cargo.toml`

- `Cargo.toml`: `[target."cfg(windows)".dependencies]`의 `windows-sys` features에 `Win32_System_Threading`, `Win32_Foundation` 추가(기존 `Win32_System_Console`과 함께). notify-rust가 이미 `windows-sys`를 끌어오므로 새로 받는 크레이트 없음.
- `pidfile.rs`:
  - `pub fn pid_file_path() -> Option<PathBuf>` — `dirs::data_dir()?/rooster/rooster.pid` (`db::default_db_path`와 같은 디렉토리).
  - `fn process_alive(pid: u32) -> bool`:
    - `#[cfg(unix)]`: `libc::kill(pid, 0) == 0` (신호 미발송, 존재 확인만 — `api/mod.rs`의 `parent_alive`와 동일 관용구).
    - `#[cfg(windows)]`: `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid)` → 핸들이 non-null이고 `GetExitCodeProcess`가 `STILL_ACTIVE`면 살아있음. 핸들은 `CloseHandle`로 정리. (이 저장소는 Windows 툴체인이 없어 API 문서 기준 작성 — 기존 Windows 경로와 같은 상태.)
    - `#[cfg(not(any(unix, windows)))]`: `false` (검증 불가 → stale로 간주, 3개 타깃 OS는 전부 해당 없음).
  - `pub fn acquire() -> Result<Guard, String>`:
    1. `pid_file_path()` 확보(없으면 조용히 `Guard::noop` 반환 — 가드 기능 없이 진행, 데이터 디렉토리를 못 구하는 예외 상황).
    2. 부모 디렉토리 생성(`create_dir_all`).
    3. `OpenOptions::new().write(true).create_new(true).open(path)` 시도:
       - 성공 → 자기 PID 기록, `Guard { path }` 반환.
       - `ErrorKind::AlreadyExists` → 파일에서 PID 파싱:
         - `process_alive(pid)` → `Err(format!("이미 다른 엔진이 실행 중입니다 (PID {pid})"))`
         - 죽었거나 파싱 실패(stale) → 파일 삭제 후 `create_new` 1회 재시도 → 자기 PID 기록, `Guard` 반환.
  - `pub struct Guard { path: Option<PathBuf> }` + `impl Drop` — `path`가 `Some`이면 파일 삭제(실패는 무시, 로그만). `Guard::noop()` 생성자.
- `main.rs` `Commands::Run`의 **초기화 순서**:
  1. `let _pid_guard = match pidfile::acquire() { Ok(g) => g, Err(msg) => { eprintln!("{msg}"); std::process::exit(1); } };` — **`logging::init()`보다 먼저**. Windows에서 `logging::init()`이 콘솔을 떼어내므로(#50), 그 전에 실행해야 "이미 실행 중" 메시지가 사용자 터미널에 보인다.
  2. `logging::init()` / `logging::init_level(...)`
  3. `db::connect(...)` (실패 시 조기 `return` — 이때도 `_pid_guard`가 drop되며 파일 정리)
  4. `config::resolve_port` / `resolve_check_interval`
  5. `api::run(...).await`
  6. 반환 → `_pid_guard` drop → `rooster.pid` 제거
  - graceful shutdown(SIGINT/SIGTERM → `api::run` 반환 → `main` 복귀)이면 Drop이 돈다. `kill -9`·`panic=abort`면 파일이 남지만 다음 기동 시 `process_alive`가 stale로 판정해 덮어쓴다.

**테스트**(`#[cfg(test)]` in `pidfile.rs`):
- `process_alive_own_process_is_true` (unix), `process_alive_reaped_child_is_false` (unix) — `api/mod.rs`의 `parent_watch_tests`와 동형.
- `acquire_writes_pid_and_guard_removes_on_drop` — 임시 디렉토리로 `pid_file_path`를 대체할 수 있게 `acquire_at(path: &Path)` 내부 함수로 분리하고 그걸 테스트(공개 `acquire()`는 `acquire_at(pid_file_path()?)` 래퍼).
- `acquire_at_reclaims_stale_file` — 죽은 PID(방금 수확한 자식)를 담은 파일을 미리 만들어두고 `acquire_at`이 성공하는지.
- `acquire_at_refuses_when_pid_alive` — 자기 PID를 담은 파일 → `Err`.

---

## 초기화 순서 요약 (`main.rs` `Commands::Run`)

```
pidfile::acquire()      ← 신규. logging 이전 (Windows 콘솔 분리 전에 거부 메시지 노출)
  └ 실패 → eprintln! + exit(1)
logging::init()
logging::init_level(config::resolve_log_level())
db::connect(config::resolve_db_path(db))
  └ 실패 → return (pid_guard drop → 파일 정리)
config::resolve_port(port) / config::resolve_check_interval()
api::run(conn, db_path, port, check_interval, parent_pid).await
  └ 반환 → pid_guard drop → rooster.pid 제거
```

## 플랫폼 분기 지점

| 위치 | unix | windows | 기타 |
|------|------|---------|------|
| `pidfile::process_alive` | `libc::kill(pid, 0)` | `windows-sys` `OpenProcess` + `GetExitCodeProcess` | `false` (stale 간주) |
| `notify::send_raw` | (분기 없음) | `app_id("rooster")` + `sound_name("Default")` | — |
| macOS 알림 정체성 | `ensure_macos_application_identity` (macos만 실동작) | no-op | no-op |

`process_alive`의 Windows 분기는 Windows 툴체인 부재로 API 문서 기준 작성 — 다른 Windows 경로(`api/mod.rs` `shutdown_signal`의 `#[cfg(windows)]`, `logging.rs` 콘솔 분리)와 동일한 검증 상태다.

## 서비스 의존성

새로 추가되는 컴포넌트 간 의존 없음. `pidfile::Guard`는 `main`의 `Run` arm이 소유하며 `AppState`·스케줄러와 독립적이다. `notify-test`는 `notify.rs`만, `status --json`은 `client.rs` + `config.rs`만 쓴다.

---

## 완료 기준

### 커밋 단위 (각 Task)
- 해당 Task의 단위 테스트 통과.

### Phase 완성 단위
- `cargo test --release` 전부 통과.
- `cargo clippy --release --all-targets` 0 경고.
- `cargo fmt --check` 통과.
- 실기 확인 (macOS):
  - **#71**: `rooster notify-test` → OS 토스트 1개 표시 + 결과 줄 출력. `rooster notify-test --game 마비노기 --title "테스트"` → 토스트 summary/body에 인자 반영. 알림 권한이 꺼진 상태 → 사람이 읽을 수 있는 에러 + `$?` 비영점.
  - **#72**: `curl -s localhost:57123/healthz` → `200` + `{"uptime_seconds": N}`. `/status`로 오래 걸리는 요청이 DB 락을 잡고 있는 동안에도 `/healthz`가 즉답하는지(가능하면) 확인.
  - **#73**: 엔진 정지 상태에서 `rooster status; echo $?` → `2`. 엔진 정상 기동 후 `rooster status --json | jq .` 파싱 성공 + `echo $?` → `0`. `rooster.env`의 `schedule_check_interval_secs`를 아주 크게 잡거나 스케줄러가 멈춘 상태를 흉내 내 `1` 확인.
  - **#74**: 엔진 실행 중 두 번째 `rooster run` → `이미 다른 엔진이 실행 중입니다 (PID nnn)` + `$?` 비영점. 첫 엔진 `kill -9` 후 재기동 → stale PID 무시하고 정상 기동. 정상 종료(Ctrl+C) 후 `rooster.pid` 파일이 사라졌는지 확인.
- 크로스 플랫폼: Windows/Linux는 툴체인 부재로 빌드·실기 미확인(기존 캐비엇 유지). Windows `process_alive`는 API 문서 기준.

## 위키 반영

- `requirements/status/rooster-req-status.md`에 FR 3건 추가:
  - **FR-STATUS-003**: `/healthz` 경량 생존 엔드포인트 (DB 미접근).
  - **FR-STATUS-004**: `status --json` + 상태별 종료 코드 (`0`/`1` stale/`2` 연결 불가).
  - **FR-STATUS-005**: 엔진 단일 인스턴스 가드 (`rooster.pid`, 중복 기동 시 명확한 메시지 + 비영점 종료).
- `notify-test`는 지원용 유틸리티라 FR 신설 없이 `requirements/notification` 개요에 한 줄 추가 검토(진단 커맨드).
- ADR: PID 파일은 경량 메커니즘이고 패널에 단일 인스턴스 락 선례가 있어 별도 ADR을 만들지 않는다.
- `plan/plan-index.md`에 Phase 7·8 행 추가(현재 Phase 6까지만 등재됨).
- `progress.md` Phase 진행 현황(엔진) 표에 Phase 8 행 추가 + 변경 로그.
- 릴리스 시 `patch-notes.md`에 `[엔진]` 항목 추가.
