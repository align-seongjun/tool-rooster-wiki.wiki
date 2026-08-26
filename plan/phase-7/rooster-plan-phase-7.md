# Phase 7 — 커스텀 주기(N일 간격) 지원

**목표**: 일일/주간/월간/일회성 4종만 지원하던 반복 주기에, 격주·4주 등 임의 간격을 위한 `custom` 주기를 추가한다(이슈 #42, devel0624 제보 — "격주로 초기화되는 경우", "매월 1일이 아니라 4주 단위로 진행되는 경우"). 스키마 확장이 필요한 기능 요청이라 버그 수정과 분리해 Plan Mode로 설계 후 별도 Phase로 진행하기로 보류해뒀던 것.

핵심 설계 결정: 주기 단위는 N일로 일반화(CLI에서 `--unit days|weeks`로 받아 내부는 일 단위로 통일). `tasks.period_type`의 SQLite CHECK 제약(`daily`/`weekly`/`monthly`/`once`)을 갱신하려면 이 프로젝트 최초의 실제 마이그레이션이 필요했다 — 지금까지 스키마는 `CREATE TABLE IF NOT EXISTS`뿐이라 기존 사용자 DB는 새 바이너리를 받아도 CHECK이 갱신되지 않기 때문.

---

## 작업 항목 (이슈 #42 하나로 처리, PR #52)

1. `db.rs` — `PRAGMA user_version` 게이팅 마이그레이션(신규 테이블 생성 → 데이터 복사 → 기존 테이블 삭제 → 리네임 순서, `tasks` DDL은 `tasks_table_ddl()` 헬퍼로 공유), CHECK 제약에 `'custom'` 추가
2. `completions.rs` — `reset_rule` 포맷 `"{간격(일)} {기준일시}"`(예: `"14 2026-08-01T09:00:00"`) 파싱(`parse_custom_rule`), `current_cycle_start`의 custom 분기(`div_euclid` 기반, 기준일시가 미래여도 과거 방향 역산), `advance_one_period`에 `reset_rule` 파라미터 추가
3. `tasks.rs` — `PERIOD_TYPES`에 `'custom'` 추가(나머지 검증은 기존 periodic 분기 재사용)
4. `main.rs` — CLI `Period::Custom` + `Unit(Days|Weeks)`, `--every`/`--unit`/`--anchor` 플래그(anchor는 날짜만, 시각은 기존 `--hour`/`--minute` 재사용). `build_schedule`의 위치 인자가 8개가 되어 `clippy::too_many_arguments`에 걸려 `AddSchedule` 구조체로 정리
5. 위키 문서(데이터 모델/요구사항 FR-GAME-002B 신설/용어 사전) 반영

## 완료 기준

- `cargo test --release` 95개 전부 통과, `cargo clippy --release` 0 경고
- 실제 운영 중이던 `rooster.db` 사본(게임 2개/숙제 2개/완료 이력 3개)에 새 바이너리로 `serve`를 띄워 마이그레이션이 데이터를 보존하면서 `'custom'` insert를 허용하게 되는 것 확인(운영 파일은 직접 건드리지 않고 격리된 사본으로 검증)
- CLI E2E: `rooster add --period custom --every 2 --unit weeks --anchor 2026-08-24 --hour 9 --notify-before 30` 등록 → `list`/`/tasks`의 `next_deadline_at`이 기준일+14일(`2026-09-07T09:00:00`)로 정확히 계산되는 것 확인
