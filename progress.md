# rooster 진행 상태

> 이 파일은 현재 개발 진행 상태를 추적합니다.
> 버전 관리 대상이 아닌 **가변 문서**입니다 — 작업 완료 시 직접 갱신합니다.

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **현재 Phase** | Phase 5 완료 |
| **마지막 갱신** | 2026-08-14 |
| **다음 작업** | Phase 6 — GUI 스파이크 (PR #33 출력 포맷 가독성 개선 병합 대기 중) |

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-08-13 | [x] `030f5ac`/`a173178` 2026-08-13 | [ ] | 0 — 프로젝트 셋업 | [계획](rooster-plan-phase-0) | 엔진 레포 + 위키 레포 각각 초기 커밋 |
| [x] 2026-08-13 | [x] `43c1cdc` 2026-08-13 | [ ] | 1 — 데이터 모델 + 엔진 코어 | [계획](rooster-plan-phase-1) | PR #22, 이슈 #1~#4 |
| [x] 2026-08-13 | [x] `4742c91` 2026-08-13 | [ ] | 2 — 로컬 HTTP API | [계획](rooster-plan-phase-2) | PR #24, 이슈 #5~#8, #23 |
| [x] 2026-08-13 | [x] `852aa0b` 2026-08-13 | [ ] | 3 — CLI 클라이언트 | [계획](rooster-plan-phase-3) | PR #25, 이슈 #9~#11 |
| [x] 2026-08-13 | [x] `c375291` 2026-08-13 | [ ] | 4 — 스케줄링 + 알림 | [계획](rooster-plan-phase-4) | PR #26, 이슈 #12~#15 |
| [x] 2026-08-13 | [x] `524bfd3`/`0b8118c` 2026-08-13 | [x] 2026-08-14 | 5 — 엔진 생명주기 (OS 서비스 등록) | [계획](rooster-plan-phase-5) | PR #27, #31, 이슈 #16~#19, #28, #30 |
| [x] 2026-08-13 | [ ] | [ ] | 6 — GUI 스파이크 | [계획](rooster-plan-phase-6) | |

- **인지**: `[x] YYYY-MM-DD` — Phase 계획 수립 완료, 세부 작업 항목 정의
- **대응**: `[x] {커밋해시} YYYY-MM-DD` — 구현 완료, 최종 커밋
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 동작 확인 완료
- **계획**: 해당 Phase의 세부 작업 항목이 정의된 계획 문서 링크

---

## 문서 작업 현황

| 인지 | 대응 | 확인 | 문서 | 비고 |
|------|------|------|------|------|
| [x] 2026-08-13 | [x] 2026-08-13 | [ ] | 요구사항 8개 영역 + 통합 스냅샷 | tool-rooster-notes 기반 작성 |
| [x] 2026-08-13 | [x] 2026-08-13 | [ ] | 아키텍처 6개 영역 + ADR 5개 + 통합 스냅샷 | tool-rooster-notes 기반 작성 |
| [x] 2026-08-13 | [x] 2026-08-13 | [ ] | 가이드라인 4개 영역 + 통합 스냅샷 | |
| [x] 2026-08-13 | [x] 2026-08-13 | [ ] | 개발 계획 overview + Phase 0~6 + 통합 스냅샷 | |
| [x] 2026-08-13 | [x] 2026-08-13 | [ ] | 용어 사전 | |

- **인지**: `[x] YYYY-MM-DD` — 문서 작성 필요성 인지
- **대응**: `[x] YYYY-MM-DD` — 문서 작성 완료 (문서는 커밋 해시 대신 날짜만 기록)
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 내용 검토 완료

---

## 변경 로그

| 일시 | 내용 |
|------|------|
| 2026-08-13 | 위키 스캐폴드 생성 |
| 2026-08-13 | 바이너리 이름 `rooster`로 가배정, `tool-rooster-engine` cargo 프로젝트 생성(clap/axum/tokio/rusqlite/serde/chrono 의존성 + CLI 서브커맨드 스텁) |
| 2026-08-13 | 위키 requirements/architecture(+ADR)/guidelines/plan/glossary 전체 콘텐츠 작성 (tool-rooster-notes 원본 논의 기반) |
| 2026-08-13 | GitHub 연동: `tool-rooster-engine`(private), `tool-rooster-wiki`(public) 레포 생성 및 최초 push, 양쪽에서 서로를 가리키는 링크 추가 |
| 2026-08-13 | GitHub 이슈 워크플로우 셋업: `tool-rooster-engine`에 Phase 1~6 마일스톤/라벨/이슈 21개 미러링(Phase 0은 레포 생성 이전 완료 작업이라 제외), Projects 보드 생성(#3) + Status 4단계(Todo/In Progress/In Review/Done), 이슈 21개 보드에 소급 추가. Workflow 5종 target/on-off는 웹 UI 전용이라 사용자가 직접 설정 |
| 2026-08-13 | Phase 1(데이터 모델 + 엔진 코어) PR #22 병합(`43c1cdc`): SQLite 연결/마이그레이션(`db.rs`), games CRUD(`games.rs`), tasks CRUD 반복+once(`tasks.rs`), completions 로그 기반 완료 판정(`completions.rs`) 구현, 이슈 #1~#4 자동 종료. `game rm`은 하위 숙제가 있으면 인터랙티브 확인 대신 `--cascade` 없이는 거부하는 방식으로 리뷰 중 변경(위키 FR-GAME-001 갱신). `reset_rule`/`deadline_at` 문자열 포맷을 구현에서 확정해 `rooster-arch-data-model`에 반영 |
| 2026-08-13 | Phase 2(로컬 HTTP API) PR #24 병합(`4742c91`): axum 서버 부트스트랩(`api/mod.rs`, 포트 고정값+`ROOSTER_PORT` 오버라이드), games/tasks CRUD 엔드포인트, 완료 판정을 반영한 `GET /tasks`(상태 표시+overdue 필터), `status` 엔드포인트 구현, 이슈 #5~#8·#23 자동 종료. 원래 이슈 분해에 빠져 있던 완료 처리(`done`) 엔드포인트를 작업 중 발견해 이슈 #23으로 분리(위키 Phase 2 계획 문서에도 반영). CLI는 아직 엔진에 직접 연결된 상태 — 이 API를 실제로 소비하는 건 Phase 3 |
| 2026-08-13 | Phase 3(CLI 클라이언트) PR #25 병합(`852aa0b`): 모든 CLI 서브커맨드를 `client.rs`(reqwest) 기반 HTTP 클라이언트로 전환, `add`의 반복 숙제 스케줄 입력을 `--time` 통짜 문자열 대신 `--day`/`--hour`/`--minute` 필드별 플래그로 재설계, `import`/`export`(JSON 벌크) 구현, 이슈 #9~#11 자동 종료. 구현 중 `GET /tasks`에 `include_completed` 쿼리 파라미터를 추가(Phase 2에서 이미 병합된 엔드포인트의 하위호환 확장) — export가 완료된 once 숙제까지 포함해야 백업 손실이 없어서 |
| 2026-08-13 | Phase 4(스케줄링 + 알림) PR #26 병합(`c375291`): 스케줄 체크 루프(`scheduler.rs`), notify-before 임박 판정(`completions::next_deadline`/`advance_one_period`), `notify-rust`로 OS 네이티브 알림 발송(`notify.rs`), Windows `app_id` 폴백 대응까지 구현, 이슈 #12~#15 자동 종료. 리뷰 중 macOS에서 알림이 안 뜨는 문제 발견 → 진단 결과 코드는 정상이고 이 Mac의 Finder 알림 권한이 꺼져 있던 게 원인(레거시 API가 번들 없는 바이너리라 Finder로 위장해서 보냄), 권한을 켜자 실제로 뜨는 것까지 확인. "Finder로 위장돼 보이는" 문제의 진짜 해결(`.app` 번들링으로 고유 정체성 확보)은 Phase 5로 이관 — 위키 ADR-006에 전체 진단 과정 기록 |
| 2026-08-13 | Phase 5(엔진 생명주기) PR #27 병합(`524bfd3`): macOS launchd/Ubuntu systemd/Windows 작업 스케줄러 등록 스크립트(`packaging/`), `.app` 번들링으로 macOS 알림 발신자를 Finder 위장에서 rooster로 전환(`notify.rs`의 `set_application` 호출), `status` 이상 탐지 반영 확인, GitHub Actions 릴리스 자동화(이슈 #28) 포함, 이슈 #16~#19 자동 종료. 사용자가 직접 `install.sh`/`uninstall.sh` 실행해 launchd 등록·해제·강제종료 후 재시작까지 확인. 실사용 중 `rooster status`가 PATH에 없어 실행이 안 되는 문제(이슈 #30) 발견 → 수정 커밋을 PR #27에 push하는 걸 빠뜨려서 코드 없이 이슈만 자동 종료되는 사고가 있었고, 별도 PR #31(`0b8118c`)로 바로잡음(이슈 #30 재오픈 후 정상 종료) |
