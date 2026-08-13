# Phase 3 — CLI 클라이언트

**목표**: `main.rs`의 CLI 서브커맨드 스텁이 실제로 Phase 2의 로컬 API를 호출해 동작하도록 구현한다.

---

## 작업 항목

1. HTTP 클라이언트 연동(reqwest 등)을 각 서브커맨드(`game add/list/rm`, `add`, `list`, `done`, `rm`, `status`)에 연결
   - **`add`의 반복 숙제 스케줄 입력 방식 재설계**: Phase 1에서는 엔진 검증용으로 Phase 0 스텁의 `--time`(예: `--time "MON 09:00"`처럼 통짜 문자열)을 그대로 `reset_rule`에 흘려보냈다. Phase 3에서는 이걸 `--day mon --hour 17`(monthly는 `--day 15`처럼 일자)처럼 필드별로 쪼갠 플래그로 받고, CLI 내부에서 엔진이 기대하는 `reset_rule` 문자열 포맷(`HH:MM` / `WEEKDAY HH:MM` / `DAY HH:MM`, [data-model](rooster-arch-data-model) 참조)으로 조립해서 넘긴다 — 사용자가 따옴표로 묶은 통짜 문자열을 직접 입력하지 않아도 되게. `--minute`은 선택 플래그로 두고 기본값 0(정각) — 리셋은 보통 정각에 이뤄지는 경우가 많다는 전제.
2. `import`/`export` — JSON 벌크 인서트/덤프 ([cli-io 요구사항](rooster-req-cli-io) 참조)
3. `list --overdue` 필터링 — once 이벤트의 overdue 상태 포함

---

## 완료 기준

- 엔진을 `serve`로 기동한 상태에서, CLI로 "게임 등록 → 숙제 등록 → 조회 → 완료 처리 → 삭제" 전체 흐름이 실제로 동작
- `export` → `import` 왕복 시 데이터가 손실 없이 복원됨
