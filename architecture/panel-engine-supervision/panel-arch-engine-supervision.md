# 엔진 구동/감독 (번들 엔진 자식 프로세스)

## 개요

패널 사용자는 `panel.exe`(또는 `RoosterPanel.app`)만 실행하면 된다. 패널이 번들된 `rooster-engine`을 필요할 때 자식 프로세스로 띄우고, 그 생명주기를 감독한다. 결정 배경은 [ADR-013](013-panel-spawns-bundled-engine) 참조.

standalone `rooster`(CLI 사용자) 경로는 아무것도 바뀌지 않는다 — 이 문서는 "패널이 엔진을 데리고 다니는" 경로만 다룬다.

## 4단계

### 1. 엔진 바이너리 찾기

`current_exe()` 기준 상대경로로 `rooster-engine`을 찾는다. 배치는 플랫폼별로 다르다:

| OS | 패널 실행 파일 | 엔진 위치 |
|----|---------------|----------|
| macOS | `RoosterPanel.app/Contents/MacOS/rooster-panel` | 같은 `Contents/MacOS/` 또는 `Contents/Resources/`(번들 **안** — 알림 발신자 아이덴티티 상속을 위해) |
| Windows | `%LOCALAPPDATA%\RoosterPanel\rooster-panel.exe` | 형제 `rooster-engine.exe` |
| Linux | 설치 위치 | 형제 `rooster-engine` |

`current_exe()`는 심링크를 풀어주므로 dmg 안 `Applications` 심링크 경유 실행도 문제없다. 압축만 풀어 아무 데나 두고 실행하는 포터블 실행도 "엔진이 형제 위치에 있으면" 동작한다.

### 2. attach vs spawn

시작 시 API 고정 포트([rooster-arch-api](rooster-arch-api))에 `/status`를 던진다.

- **응답 있음** → 이미 떠 있는 엔진에 **attach**. 이 엔진은 (a) 사용자가 따로 설치한 standalone일 수도 있고 (b) 이전에 크래시한 패널이 남긴 고아일 수도 있다 — 아래 "고아 처리"로 구분한다. standalone이면 패널은 이 엔진을 자기 것으로 취급하지 않는다(teardown 대상 아님).
- **응답 없음** → 번들 엔진을 `rooster-engine run`으로 **spawn**. 설정(포트/DB 경로/로그 레벨)은 넘기지 않고 엔진 기본값과 `rooster.env`에 맡긴다 — 그래야 standalone과 DB·포트가 일관된다([config 병합](rooster-arch-overview)).

**레이스**: 패널이 spawn하는 순간 standalone 엔진의 로그인 autostart도 동시에 뜰 수 있다. 둘 다 고정 포트를 bind하려 하고 하나만 성공한다. 패널 자식이 지면(bind 실패로 조기 종료) 재기동 루프로 가지 않고 attach 모드로 전환한다.

### 3. 감독 (spawn한 경우만)

- **좀비 방지**: Unix는 전용 스레드가 `child.wait()`로 대기하며 종료를 수확한다.
- **재기동 정책**: 비정상 종료(exit ≠ 0 / 시그널)면 exponential backoff로 재기동. **60초 내 5회 실패 → 포기**, UI에 "엔진을 시작할 수 없습니다 + 로그 열기" 표시.
- **의도된 종료 구분**: 패널이 teardown으로 내린 종료인지, 크래시인지 플래그로 구분해 전자면 재기동하지 않는다.
- **readiness**: spawn 직후 `/status`가 200을 줄 때까지 짧은 간격으로 폴링(타임아웃 有). 그 전에는 UI가 데이터 로드를 시작하지 않는다.
- **stdio**: 자식 파이프를 안 읽으면 버퍼가 차 데드락 가능 → 자식 stdout/stderr는 `/dev/null`(Windows는 `NUL`)로 리다이렉트한다. 엔진은 이미 자체 파일 로깅([Windows 로그 파일 처리](rooster-arch-lifecycle))을 하므로 로그 유실 없음.

### 4. teardown

패널 종료(트레이 우클릭 "종료", [FR-PANEL-025](panel-req-lifecycle)) 시 **자신이 spawn한 엔진만** 내린다. attach한 엔진은 건드리지 않는다.

| OS | 방법 |
|----|------|
| Unix | `SIGTERM` → 타임아웃 대기 → `SIGKILL` (SIGTERM 발송에 `nix`/`libc` 필요 — Rust 표준 `Child::kill()`은 SIGKILL 직행) |
| Windows | `TerminateProcess` |

graceful shutdown용 `POST /shutdown`은 v1 제외 — SQLite WAL([ADR-003](003-storage-sqlite))이 강제 종료 후에도 DB 무결성을 보장하므로. 필요성이 관측되면(손상/버전 스큐 등) 후속 검토.

## 고아(orphan) 처리 — 3중 방어

패널이 정상 teardown을 못 하고 사라진 경우(전원 차단, `kill -9`, 패널 크래시) 자식 엔진이 남는다. 다음 패널 실행 시 포트에서 발견 → attach → "내가 띄운 건가?" 상태 소실 → 다음 종료에서 안 내림 → 패널 크래시마다 엔진 누수. 이를 막기 위해:

1. **엔진 `--parent-pid <PID>` self-exit (L1)** — spawn 시 패널 PID를 넘긴다. 엔진은 그 PID 생존을 주기적으로 확인(`kill(pid, 0)` / `OpenProcess`)하고 사라지면 스스로 종료한다. 크로스플랫폼, 엔진 레포에 플래그 하나 추가([ADR-013](013-panel-spawns-bundled-engine) 결과). standalone 실행 시엔 이 플래그를 안 주므로 영향 없음.
2. **패널 상태파일** — spawn 시 `{engine_pid, panel_pid, spawned_at}`를 앱 데이터 디렉토리에 남긴다. 다음 실행에서 포트에 엔진이 있으면 이 파일과 대조: `panel_pid`가 죽었고 `engine_pid`가 그 엔진과 일치 → 고아로 판정, 정리(kill) 후 새로 spawn하거나 입양. 파일이 없거나 안 맞으면 → 사용자의 standalone으로 간주(건드리지 않음).
3. **Windows Job Object** — 자식을 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` Job에 넣는다. 패널 프로세스가 죽는 즉시 OS가 자식을 정리한다(엔진 협조 없이도 동작하는 방어층). `windows` 크레이트 필요.

## 단일 인스턴스

패널은 단일 인스턴스로 강제한다(트레이 앱 표준 동작) — 두 패널이 각자 엔진을 spawn하려는 상황을 차단한다.

## DB 공유와 "엔진 하나" 불변식

번들 엔진과 standalone 엔진은 같은 `rooster.db`(OS 데이터 디렉토리)를 쓴다. CLI/패널/웹은 전부 HTTP 클라이언트라 DB에 직접 붙지 않고, attach 규칙이 "엔진 프로세스는 시스템에 동시 하나"를 보장하므로, 하나의 스케줄러 루프가 모든 쓰기를 직렬화한다 — 알림 중복 발송이나 `once` 태스크 이중 처리 같은 레이스가 없다.

## 버전 스큐

attach한 엔진이 번들 엔진보다 구버전일 수 있다(사용자의 오래된 standalone). 패널은 그 엔진을 올릴 권한이 없으므로 UI에 경고만 표시한다.

## 관련 문서

- [ADR-013: 패널이 번들 엔진을 자식 프로세스로 구동](013-panel-spawns-bundled-engine)
- [rooster-arch-lifecycle](rooster-arch-lifecycle) — 엔진 생명주기(standalone은 OS 매니저 위임, 패널 경로는 패널 감독)
- [panel-arch-window-lifecycle](panel-arch-window-lifecycle) — 트레이 프로세스가 창과 무관하게 상주하는 근거
- [panel-req-lifecycle](panel-req-lifecycle) — FR-PANEL-023/025/027/028
- [panel-req-engine-control](panel-req-engine-control) — 감독 상태를 사용자에게 노출하는 요구사항
