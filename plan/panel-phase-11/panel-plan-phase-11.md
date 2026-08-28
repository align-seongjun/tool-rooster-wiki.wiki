# Phase 11 — 패널 단독 완결성 (데이터/설정 관리)

**목표**: 패널이 특정 사용자 부류의 유일한 표면이 되므로([ADR-013](013-panel-spawns-bundled-engine)), CLI(`rooster config`/`export`, task·game 서브커맨드)와 로그 파일 직접 열람에만 있던 능력을 패널이 흡수한다([FR-PANEL-050~053](panel-req-management)). Phase 10(엔진 구동/감독)이 자리 잡은 뒤 착수한다.

---

## 전제

- Phase 10 완료 — 패널이 엔진을 구동/감독하고 `EngineStatus`를 안다. 이 Phase의 "엔진 재기동이 필요한 설정 변경"은 Phase 10의 `engine::ensure()`/`engine_handle.shutdown()`를 재사용한다.
- 번들 `rooster-engine` 바이너리가 항상 패널 옆에 있다(Phase 10 #91) — 내보내기/가져오기는 이걸 shell-out한다.

## 엔진 API 현황 (2026-08-28 확인)

| 필요 | 엔진 API | 상태 |
|------|----------|------|
| 숙제 삭제 | `DELETE /tasks/{id}` | 있음 |
| 게임 삭제 | `DELETE /games/{name}?cascade=` | 있음 (하위 숙제 있으면 cascade 필요) |
| 숙제 편집 | `PUT`/`PATCH /tasks/{id}` | **없음 → 엔진 동반 이슈** |
| 완료 이력 조회 | `GET /tasks/{id}/completions` | **없음 → 엔진 동반 이슈** |
| 게임 편집 | — | 게임은 이름만 있어 편집 대상 없음(범위 밖). 리네임은 엔진에 없음 |
| 내보내기/가져오기 | 별도 엔드포인트 없음 | 엔진 `backup.rs`가 기존 GET/POST를 조합. 패널은 번들 `rooster-engine export`/`import` CLI를 shell-out(검증된 로직 재사용) |

## 작업 항목 — 패널 6 (task 단위 순차, 독립 커밋 가능)

1. **숙제 삭제 + 게임 삭제** — 등록 탭(또는 숙제 탭)에 기존 항목 삭제 동작. `UiAction::DeleteTask(id)` / `DeleteGame { name, cascade }`. `DELETE /tasks/{id}`, `DELETE /games/{name}?cascade=`. 게임 삭제는 하위 숙제 개수를 보여주고 cascade 확인을 받는다(CLI `game rm`과 동일 계약).
2. **숙제 편집 폼** — 기존 숙제의 주기/마감/`notify-before` 수정. `UiAction::UpdateTask { id, ... }` → 엔진 `PUT /tasks/{id}`(동반 이슈). `reset_rule`/`deadline_at` 조립은 CLI `build_schedule`과 동일 규칙 재사용([panel-req-interaction](panel-req-interaction), 등록 폼 로직 공유). 게임 이동은 범위 밖(주기/시각/알림만).
3. **완료 이력 조회** — 숙제별 `completions` 목록 표시. 엔진 `GET /tasks/{id}/completions`(동반 이슈). 숙제 탭 항목에 "이력" 펼침 또는 별도 뷰.
4. **진단 화면** — `diagnostics.rs`. "엔진 로그 열기"(Windows `rooster.log`; macOS/Linux는 패널이 spawn한 엔진의 stdout/stderr를 null로 보내므로 — Phase 10 spawn — 로그 파일이 없다: 데이터 폴더 열기로 대체하거나, 엔진 spawn 시 로그 파일 리다이렉트를 이 Phase에서 추가할지 판단), "데이터 폴더 열기"(`/status`의 `db_path` 상위 — `open`/`explorer`/`xdg-open`), "진단 정보 복사"(엔진 버전·패널 버전·OS·연결 모드(spawn/attach)·마지막 스케줄 체크·최근 에러 → 클립보드). ([FR-PANEL-053](panel-req-management))
5. **`rooster.env` 뷰/편집** — 설정 탭에 `schedule_check_interval_secs`·`log_level` 자유 편집. `port`·`db_path`는 별도 취급: 변경 시 경고 + 확인 다이얼로그 → 파일 저장 후 `engine_handle.shutdown()` + 새 값으로 `engine::ensure()` 재구동. 파일 경로는 엔진과 동일 규칙(`dirs::config_dir()/rooster/rooster.env`). 패널의 `engine_client::resolve_port()`도 이 파일의 `port`를 읽도록 확장(현재는 `ROOSTER_PORT` env + 기본값만 — Phase 10 알려진 갭). ([FR-PANEL-050](panel-req-management))
6. **내보내기 / 가져오기** — "내보내기"는 `rooster-engine export --out <path>`, "가져오기"는 `rooster-engine import <path>`를 shell-out하고 결과(추가/스킵 개수)를 표시. 파일 대화상자는 `rfd` 크레이트. 엔진이 attach 모드여도 번들 바이너리는 옆에 있으므로 동작한다(엔진 프로세스가 아니라 CLI 호출). ([FR-PANEL-051](panel-req-management))

## 엔진 동반 이슈 (`tool-rooster-engine`, 마일스톤 없음)

- **`PUT /tasks/{id}`** — 기존 숙제의 `period_type`/`reset_rule`/`deadline_at`/`notify_before_minutes` 수정. 게임 이동은 범위 밖. 검증은 `add_task`와 동일(`build_schedule` 계약). CLI에도 `rooster edit` 서브커맨드를 같이 추가할지는 그 이슈에서 판단.
- **`GET /tasks/{id}/completions`** — 그 숙제의 완료 이력 로그(시각 목록). `completions` 테이블은 이미 있고 API 노출만 없다. 페이지네이션은 넣지 않는다(로그가 크지 않음).

## 완료 기준

- 각 패널 항목은 이슈로 미러링(`tool-rooster-panel`, 마일스톤 "Phase 11 — 패널 단독 완결성")
- `cargo build`/`clippy`/`test` 클린. 순수 로직(스케줄 조립 재사용, 진단 정보 문자열 구성, `rooster.env` 파싱/병합)은 유닛으로. UI는 액션 단위 검증.
- **골든 패스 (macOS release 빌드)**: 숙제 등록 → 편집으로 마감 변경 → 다음 알림 판정에 반영 확인 → 완료 처리 → 이력 뷰에 표시 → 내보내기 파일에 해당 숙제 포함 → 진단 정보 복사 결과에 필수 항목 전부 포함
- **`port` 변경 골든 패스**: 설정에서 포트 변경 → 확인 → 패널이 엔진을 새 포트로 재구동하고 정상 연결
- Windows/Linux 실기 확인은 사용자에게

## 범위 밖

- 게임 리네임/편집, 숙제의 게임 이동
- 자동 업데이트, 알림 튜닝(리드타임/스누즈/방해 금지 시간대) → 미정, 별도 Phase
- macOS/Linux에서 패널 spawn 엔진의 로그 파일화 — task 4에서 필요성 판단 후 별도 처리 가능
