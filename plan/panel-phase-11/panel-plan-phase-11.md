# Phase 11 — 패널 단독 완결성 (데이터/설정 관리)

**목표**: 패널이 특정 사용자 부류의 유일한 표면이 되므로([ADR-013](013-panel-spawns-bundled-engine)), CLI(`rooster config`/`export`, task·game 서브커맨드)와 로그 파일 직접 열람에만 있던 능력을 패널이 흡수한다([FR-PANEL-050~053](panel-req-management)). Phase 10(엔진 구동/감독)이 자리 잡은 뒤 착수한다.

---

## 전제

- Phase 10 완료 — 패널이 엔진을 구동/감독하고 `EngineStatus`를 안다. 이 Phase의 "엔진 재기동이 필요한 설정 변경"은 Phase 10의 `engine::ensure()`/`teardown()`를 재사용한다.
- 새 엔진 API는 최소화한다 — 대부분 기존 로컬 HTTP API로 커버되고, `export`/`import`가 API에 없으면 엔진 레포 이슈로 분리.

## 작업 항목 (task 단위 순차, 독립 커밋 가능)

1. **게임/숙제 편집·삭제** — `ui`의 등록 탭에 기존 항목 편집 폼(마감/주기/`notify-before` 수정)과 삭제 동작. `UiAction::UpdateTask`/`DeleteTask`/`UpdateGame`/`DeleteGame`. 검증은 CLI `build_schedule`과 동일 규칙 재사용([panel-req-interaction](panel-req-interaction)). 엔진 API에 update/delete 엔드포인트가 있는지 먼저 확인, 없으면 엔진 이슈.
2. **완료 이력 조회** — 숙제별 `completions` 목록 표시. 엔진 API로 이력을 받는 경로 확인.
3. **진단 화면** — `diagnostics.rs`. "엔진 로그 열기"(OS별 경로 — Windows `rooster.log`, macOS/Linux는 launchd/journal 경로 또는 spawn 시 리다이렉트 경로), "데이터 폴더 열기"(`rooster.db` 디렉토리), "진단 정보 복사"(엔진 버전·패널 버전·OS·연결 모드·마지막 스케줄 체크·최근 에러 → 클립보드). ([FR-PANEL-053](panel-req-management))
4. **`rooster.env` 뷰/편집** — 설정 탭에 `schedule_check_interval_secs`·`log_level` 자유 편집. `port`·`db_path`는 별도 취급: 변경 시 경고 + 확인 다이얼로그 → 저장 후 `engine::teardown()` + 새 값으로 `engine::ensure()`. ([FR-PANEL-050](panel-req-management))
5. **내보내기 / 가져오기** — "내보내기"로 게임/숙제/이력을 파일 저장(`rooster export` 대응). 엔진 import 기능이 있으면 "가져오기"도. 파일 대화상자는 `rfd` 크레이트. ([FR-PANEL-051](panel-req-management))

## 완료 기준

- 각 항목은 이슈로 미러링(`tool-rooster-panel`, 마일스톤 "Phase 11")
- `cargo build`/`clippy`/`test` 클린. UI 상호작용 테스트: 편집 폼 제출이 올바른 `UiAction`을 내는지, `port` 변경이 확인 다이얼로그를 거치는지([vitest-dom-testing 대응 — egui는 `egui_kittest` 또는 액션 단위 검증])
- **골든 패스 (macOS release 빌드)**: 숙제 등록 → 편집으로 마감 변경 → 다음 알림 판정에 반영 확인 → 완료 처리 → 이력에 표시 → 내보내기 파일에 해당 숙제 포함 → 진단 정보 복사 결과에 필수 항목 전부 포함
- `port` 변경 골든 패스: 설정에서 포트 변경 → 확인 → 패널이 엔진을 새 포트로 재구동하고 정상 연결
- Windows/Linux 실기 확인은 사용자에게

## 범위 밖

- 자동 업데이트, 알림 튜닝(리드타임/스누즈/방해 금지 시간대) → 미정, 별도 Phase
