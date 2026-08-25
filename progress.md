# rooster 진행 상태

> 이 파일은 현재 개발 진행 상태를 추적합니다.
> 버전 관리 대상이 아닌 **가변 문서**입니다 — 작업 완료 시 직접 갱신합니다.

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **rooster(엔진)** | Phase 6 완료 — 계획된 6개 Phase 전부 완료 |
| **rooster-panel** | Phase 6 완료 — 계획된 6개 Phase 전부 완료, v0.1.0 릴리스 |
| **discord-bugbot** | 시험 운영 중 — tool-rooster 컨테이너 폴더 안, rooster 제품군은 아님 |
| **마지막 갱신** | 2026-08-15 |
| **다음 작업** | rooster-panel Windows 자동 실행 + install.ps1 실기 확인(사용자 예정, Phase 3/6 겸용). 엔진 재설치는 사용자가 다음 실사 때 직접 진행(현재 의도적으로 미설치 상태) |

---

## Phase 진행 현황 — rooster (엔진)

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-08-13 | [x] `030f5ac`/`a173178` 2026-08-13 | [ ] | 0 — 프로젝트 셋업 | [계획](rooster-plan-phase-0) | 엔진 레포 + 위키 레포 각각 초기 커밋 |
| [x] 2026-08-13 | [x] `43c1cdc` 2026-08-13 | [ ] | 1 — 데이터 모델 + 엔진 코어 | [계획](rooster-plan-phase-1) | PR #22, 이슈 #1~#4 |
| [x] 2026-08-13 | [x] `4742c91` 2026-08-13 | [ ] | 2 — 로컬 HTTP API | [계획](rooster-plan-phase-2) | PR #24, 이슈 #5~#8, #23 |
| [x] 2026-08-13 | [x] `852aa0b` 2026-08-13 | [ ] | 3 — CLI 클라이언트 | [계획](rooster-plan-phase-3) | PR #25, 이슈 #9~#11 |
| [x] 2026-08-13 | [x] `c375291` 2026-08-13 | [ ] | 4 — 스케줄링 + 알림 | [계획](rooster-plan-phase-4) | PR #26, 이슈 #12~#15 |
| [x] 2026-08-13 | [x] `524bfd3`/`0b8118c` 2026-08-13 | [x] 2026-08-14 | 5 — 엔진 생명주기 (OS 서비스 등록) | [계획](rooster-plan-phase-5) | PR #27, #31, 이슈 #16~#19, #28, #30 |
| [x] 2026-08-13 | [x] `a145271` 2026-08-13 | [x] 2026-08-14 | 6 — GUI v1(상태 대시보드) | [계획](rooster-plan-phase-6) | PR #36, 이슈 #20 (#21은 재정의 과정에서 not planned로 종료) |

## Phase 진행 현황 — rooster-panel (트레이 GUI 패널)

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-08-14 | [x] `824d8bd` 2026-08-14 | [x] 2026-08-14 | 1 — 트레이 상주 + 상태 모니터링 (읽기 전용) | [계획](panel-plan-phase-1) | PR #12, 이슈 #1~#4 |
| [x] 2026-08-14 | [x] `c5b7229` 2026-08-14 | [x] 2026-08-14 | 2 — 인터랙션 (완료 처리 + 게임/숙제 등록) | [계획](panel-plan-phase-2) | PR #13, 이슈 #5~#7 |
| [x] 2026-08-14 | [x] `bfc9660` 2026-08-14 | [ ] (Windows 실기 확인 대기) | 3 — 자동 실행 자체 등록 | [계획](panel-plan-phase-3) | PR #14, 이슈 #8~#11 |
| [x] 2026-08-14 | [x] `aa82c43` 2026-08-14 | [x] 2026-08-14 (macOS) | 4 — 배포 (엔진 번들 릴리스) | [계획](panel-plan-phase-4) | PR #19·#20, 이슈 #15~#18, v0.1.0 |
| [x] 2026-08-15 | [x] `9cba451` 2026-08-15 | [x] 2026-08-15 (macOS) | 5 — 패널 자체 macOS 앱 설치 | [계획](panel-plan-phase-5) | PR #25, 이슈 #21~#24, v0.1.0 재릴리스 |
| [x] 2026-08-15 | [x] `34340d5` 2026-08-15 | [x] 2026-08-15 (macOS) | 6 — 배포 후 UX 정리 | [계획](panel-plan-phase-6) | PR #30, 이슈 #27~#29, v0.1.0 재릴리스 |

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
| 2026-08-13 | Phase 5 마무리 후 실사용 중 두 가지 추가 수정: (1) CLI `status`/HTTP API JSON 응답 가독성 개선(이슈 #32, PR #33, `a025fb3`) — `PrettyJson<T>` 응답 래퍼 추가, `status` 출력을 여러 줄로 재구성. (2) 설치 스크립트가 `target/release` 바이너리 존재 여부만 보고 재빌드를 건너뛰어 소스 변경 후에도 구버전이 설치되던 문제 수정(이슈 #34, PR #35, `173d944`) — 파일 존재 체크 제거, 항상 `cargo build --release` 호출(cargo 증분 빌드에 위임) |
| 2026-08-13 | Phase 6(GUI) 진행 방향을 "API 검증용 최소 스파이크"에서 "상태 대시보드 v1"로 재정의 — 엔진/CLI(Phase 1~5)가 이미 안정적으로 완료돼 검증 후 버릴 스파이크의 근거가 약해졌다고 판단. 이슈 #20을 대시보드 범위로 재정의, #21(게임 등록 폼)은 CRUD가 아니라 모니터링에 집중하기로 하면서 not planned로 종료. PR #36 병합(`a145271`): `/status` 폴링 기반 연결 상태·스케줄러 신선도(FR-STATUS-002) 표시, `/tasks` 임박/지남 하이라이트, 최근 알림 이력, DB 경로+복사, 자동 새로고침. 처음엔 정적 페이지를 `file://`로 열고 엔진에 `CorsLayer::permissive()`를 추가하려 했으나 로컬 API를 임의 웹사이트에 열어주는 과한 보안 완화라 판단 → 엔진이 대시보드를 `GET /`로 직접 서빙(같은 origin, CORS 불필요, 단일 바이너리 원칙과도 부합)하는 방식으로 변경. 브라우저 알림 API 활용과 DB 위치 파일탐색기 직접 열기는 검토 후 미채택. FR-STATUS-002는 스케줄러 체크 주기를 실제로 얼려 대시보드 표시가 "정상"→"지연 의심"으로 바뀌는 것까지 실제 확인 — 계획된 Phase 1~6 전부 완료 |
| 2026-08-14 | `tool-rooster-panel`(트레이 상주 GUI 패널, 엔진과 완전히 별도 프로젝트) 착수 — 배경/기술 스택은 ADR-007, 요구사항/아키텍처/계획은 `panel-*` 프리픽스로 이 위키에 함께 기록(carrier+wiki 인프라를 새로 안 만들고 기존 위키 공유). 이름은 "tray"(트레이에만 상주하는 느낌) → "companion"(향후 테마 선택형 버디가 나올 경우 그쪽에 더 어울려 충돌 위험) 검토 후 최종 "panel"로 확정 — 위키 파일/링크/FR-ID 전체 리네임(`e6b74bc`). GitHub 레포/마일스톤(Phase 1~3)/라벨/이슈 11개 생성, 기존 Projects 보드(#3)에 엔진과 함께 편입. 로컬 스캐폴드 중 Phase 1 이슈 #1(트레이 아이콘 최소 골격)의 실제 구현까지 겹쳐서 진행해버린 걸 사용자가 지적 — GitHub 연동(레포+이슈) 먼저 완료한 뒤 이슈 #1에 `refs #1`로 정식 커밋하는 것으로 바로잡음. eframe 렌더링 백엔드는 기본값 wgpu 대신 glow(OpenGL) 선택, winit 이벤트 루프를 앱이 직접 제어(`eframe::run_native` 대신) — macOS에서 네이티브 이벤트 루프 없이는 트레이 아이콘(NSStatusItem)이 안 뜨는 것을 스캐폴드 중 확인하고 알아낸 결정이라 위키에 소급 기록(`443f1f0`) |
| 2026-08-14 | Phase 1(트레이 상주 + 상태 모니터링) PR #12 병합(`824d8bd`): 트레이 아이콘(winit `EventLoopProxy`로 클릭 이벤트를 루프에 전달 — 별도 채널이라 기본 `ControlFlow::Wait`에서는 놓칠 뻔했음), 엔진 API 클라이언트, 온디맨드 상태 창(`eframe::run_native` 대신 glutin+egui_glow 직접 통합, "닫기=파괴" 정책), 한글 폰트(OS 폰트를 창 생성 시점에 런타임 로드 — `AppleGothic.ttf`가 macOS 온디맨드 폰트 자산 시스템 때문에 사라지는 걸 실제로 겪고 상시 존재하는 `AppleSDGothicNeo.ttc`로 교체) 구현, 이슈 #1~#4. 메모리 실측: `ps` RSS는 닫아도 215MB 유지됐지만 macOS `leaks` 도구로 직접 확인한 결과 실제 누수는 0바이트(도달 가능한 힙 21.75MB) — 사용자가 Activity Monitor로 독립 확인한 값(~130MB)도 `leaks`의 Physical footprint(139.9M)와 일치, RSS만 할당자의 페이지 재사용 대기 때문에 높게 보였다는 게 세 도구로 교차 검증됨. **레포 기본 브랜치 사고**: `gh repo create` 직후 `main`이 아닌 feature 브랜치가 먼저 push돼서 그게 기본 브랜치로 잡혔고, 나중에 `main`으로 PR을 열어 병합했는데도(브랜치 이름은 main이어도 실제 기본 브랜치가 아니어서) `Closes #N`이 발동 안 해 이슈 #1~#4가 안 닫히는 사고 발생 → 기본 브랜치를 `main`으로 정정 후 수동으로 닫음, `~/agent-rules/guidelines/project-bootstrap-order.md`에 재발 방지 체크리스트 추가. **Projects 보드 Auto-add 제약 발견**: 보드가 engine 레포로만 Auto-add 설정돼 있었는데, 워크플로우당 레포 하나만 지정 가능하고 복제(레포 추가)는 GitHub 유료 플랜 전용이라 panel 레포는 필터에 못 넣음 — 여러 레포 걸친 작업 시엔 수동 `item-add`, 한 레포에 작업이 몰릴 땐 그 레포로 필터를 바꾸는 방식으로 운영하기로 함(`issue-tracking.md`에 기록), 이번엔 사용자가 필터를 panel로 전환 |
| 2026-08-14 | Phase 2(인터랙션) PR #13 병합(`c5b7229`): 완료 처리(상태 창 숙제 목록에 "완료" 버튼, `POST /tasks/{id}/done`), 게임 등록 폼(텍스트 입력 + 버튼, `POST /games`, 201/409만 정상 처리), 숙제 등록 폼(게임 선택 드롭다운·주기(Daily/Weekly/Monthly/Once) 선택에 따른 조건부 입력 필드·알림 사전 통지 시간) 구현, 이슈 #5~#7. `build_schedule` 로직(요일/월중일자/시각 조합 → `reset_rule`/`deadline_at` 문자열 조립)은 CLI(`tool-rooster-engine`의 `main.rs`)와 동일한 포맷을 그대로 패널 쪽(`ui.rs`)에 재구현 — 두 클라이언트가 같은 엔진 API 계약을 따르므로 포맷을 어긋나게 두면 한쪽에서 등록한 숙제가 다른 쪽에서 깨져 보일 위험이 있어서. 새 게임은 숙제가 하나도 없으면 `/tasks` 응답에 안 잡혀 등록 폼 드롭다운에 못 보일 수 있어 `GET /games` 폴링을 별도로 추가(`fetch_games`). 쓰기 액션(완료/게임 등록/숙제 등록)은 UI 스레드를 막지 않도록 백그라운드 스레드에서 실행 후 `PollUpdated`로 창을 깨워 다음 정기 폴링(10초)을 기다리지 않고 바로 최신 상태 반영. 완료 처리(버튼 클릭 → 목록에서 사라짐)·게임 등록·숙제 등록(폼 제출 → UI 반영)까지 실제 운영 중인 엔진에 대고 전부 수동 확인 완료 |
| 2026-08-14 | Phase 3(자동 실행 자체 등록) PR #14 병합(`bfc9660`): macOS는 앱이 직접 `~/Library/LaunchAgents` LaunchAgent plist를 쓰고 `launchctl load`/`unload` 호출(엔진의 launchd 등록과는 별개 메커니즘, 별도 라벨 `io.github.align-seongjun.rooster-panel`), Windows는 레지스트리 `HKCU\...\Run` 키 값 등록/삭제(시작 프로그램 폴더 바로가기 대신 선택 — `.lnk` 생성 없이 값 하나면 충분해서, `winreg` 크레이트를 windows 타겟 전용 의존성으로 추가), Ubuntu는 XDG 자동시작(`~/.config/autostart/*.desktop`, best-effort), 상태 창에 "설정" 섹션 + "로그인 시 자동 실행" 체크박스로 연결, 이슈 #8~#11. macOS는 실제 release 빌드로 체크박스 켜기/끄기 각각 → plist 생성+launchctl 등록, plist 삭제+언로드까지 왕복 확인. Windows는 `x86_64-pc-windows-gnu` 타겟 `cargo check` 통과만 확인(개발 환경이 macOS라 실기 확인 불가 — **사용자가 나중에 직접 Windows에서 확인 후 피드백 예정**). Ubuntu는 `x86_64-unknown-linux-gnu` 타겟 `cargo check` 자체가 `tray-icon`의 네이티브 GTK 의존성(gdk-sys/atk-sys) 때문에 크로스 컴파일 sysroot 없이는 원천적으로 불가능함을 확인 — Ubuntu가 애초에 best-effort로 분류된 실질적 이유가 이번에 명확해짐 |
| 2026-08-14 | Phase 4(배포 — 엔진 번들 릴리스) PR #19(`b11cfda`)·#20(`aa82c43`) 병합, v0.1.0 태그 릴리스: "패널만 받아도 엔진까지 자연스럽게 설치되게" 하기 위해 ADR-008 신규 작성 — 컴파일타임 임베드/GitHub Packages(ghcr.io OCI 아티팩트) 대안을 검토 후 기각, 릴리스 패키징 단계에서 엔진의 이미 빌드된 릴리스 자산을 그대로 가져와 번들하는 방식(B안) 채택. 패널 릴리스 워크플로우가 `ENGINE_REPO_PAT`(사용자가 직접 발급해 시크릿 등록, 이슈 #15)로 private인 `tool-rooster-engine`의 최신 릴리스를 받아 `engine/`에 넣고 패널 바이너리와 함께 하나의 zip/tar.gz으로 첨부(이슈 #16). 설정 화면에 "엔진 설치" 버튼 추가 — 번들된 `engine/install.sh`(macOS/Linux)·`engine/register-task.ps1`(Windows)를 그대로 실행(엔진 설치 로직 재구현 없이 이미 검증된 스크립트 재사용), 실행 결과를 화면에 표시 후 즉시 재폴링(이슈 #17). 검증 과정에서 실사용 버그 두 가지 추가 발견해 같이 수정: 페이지 전체 세로 스크롤 부재(설치 스크립트 출력이 길면 창 밖으로 잘림), 창 리사이즈 시 GL 서피스 미조정(텍스트가 세로로 늘어져 보임). 엔진 v0.1.0 릴리스(`tool-rooster-engine`, 이 프로젝트 최초 태그 릴리스) 먼저 만든 뒤 패널 v0.1.0 태그 — 최초 실행에서 Ubuntu 잡이 `cargo build --release`에서 tray-icon의 GTK 바인딩(glib-sys)이 pkg-config로 glib-2.0을 못 찾아 실패(로컬 크로스 컴파일과 달리 CI는 네이티브 러너라 `apt-get install libgtk-3-dev libayatana-appindicator3-dev libxdo-dev`로 해결 가능함을 확인, PR #20) → 태그를 다시 찍어 3개 OS 모두 성공 확인(이슈 #18). macOS 자산을 실제로 다운로드해 통째로 왕복 검증: 압축 해제된 구조(`rooster-panel` + `engine/{rooster,install.sh,uninstall.sh,Info.plist,*.plist.template}`) 확인 → 번들된 `install.sh` 직접 실행 → 1~6단계(바이너리 설치/`.app` 번들/LaunchServices 등록/로그 디렉토리/LaunchAgent 등록/launchctl 로드) 성공, 7단계(sudo 필요한 CLI 심볼릭 링크)만 대화형 터미널 부재로 실패(문서에 이미 알려진 제약으로 기록된 그대로) → 엔진 재기동 확인(`uptime_seconds` 리셋됨, 게임/숙제 데이터는 DB를 안 건드려 그대로 보존) → 압축 해제된 패널 바이너리 자체도 정상 실행 확인. Windows/Ubuntu 실기 확인은 Phase 3의 Windows 건과 함께 사용자가 추후 진행 |
| 2026-08-15 | Phase 5(패널 자체 macOS 앱 설치) PR #25 병합(`9cba451`), v0.1.0 재릴리스: 엔진은 `.app`으로 설치되는데 패널 자신은 압축 푼 임시 위치에 남아 자동 실행이 그 경로를 가리키다 폴더를 지우면 깨지는 문제 발견. 앱 내 "Applications에 설치" 버튼(자기 자신을 복사)을 먼저 구현했으나(이슈 #21~#23) 사용자가 macOS 표준 dmg 드래그 설치를 원해 릴리스 패키징 단계에서 `.app` 번들 + dmg를 만드는 방식으로 교체(이슈 #24, #21~#23은 not planned 종료) — `packaging/macos/Info.plist` 정적 파일 분리, `release.yml`이 `RoosterPanel.app` 번들 구성 후 `hdiutil`로 dmg 생성. 사용자가 실제로 엔진을 완전히 제거(DB 백업)한 뒤 처음부터 dmg로 재현하는 실사 진행 — 엔진 설치 자체는 됐지만 macOS "응용 프로그램 설치" 관례(Program Files류 폴더 이동) 부재를 지적, 이후 디스코드 버그 리포트 작업과 함께 처리하기로 하고 잠정 보류. 엔진 재설치 후 실제 데이터로 복구 대신 사용자가 "다음 실사 때까지 미설치 상태 유지"를 선택 |
| 2026-08-15 | 별도 프로젝트로 `discord-bugbot`(private, `align-seongjun/discord-bugbot`) 신규 생성 — 디스코드 채널 REST 폴링 → 메시지 `[접두어]` 라우팅 → `gh issue create` 미러링. 라우팅을 `config.json`(로컬 전용)에서 읽어 특정 프로젝트에 종속되지 않게 설계(사용자 요청) — 지금은 tool-rooster로 시험 운영, 확장성 검증되면 별도 위치로 승격 예정. 상시 프로세스 없음(게이트웨이 미사용), macOS `launchd`로 등록했다가 "15분마다 자동으로 할 필요는 없다"는 사용자 판단으로 다시 해제 — 필요할 때 수동 실행으로 확정 |
| 2026-08-15 | Phase 6(배포 후 UX 정리) — 계획 없이 실사 중 드러난 문제를 이슈로 등록해가며 처리: (1) 엔진 설치를 패널에서 분리(이슈 #27) — `engine_install.rs`/"엔진 설치" 버튼 제거, "연결 안 됨" 상태에 안내 텍스트만("다운로드한 패키지의 engine/install.sh를 실행해주세요"). macOS `engine/` 자산을 `.app` 안(`Contents/Resources/engine`)에서 `.app` 밖(dmg 최상위)으로 이동 — Finder가 `.app` 내부를 기본적으로 안 보여줘서 사용자가 직접 찾아 실행하기 불편했음. 이 과정에서 Windows install.ps1을 "패널이 조용히 %LOCALAPPDATA%로 자기 복사" 방식으로 먼저 구현했다가, 사용자가 명시적 대화형 설치 스크립트(경로/자동실행/바로가기 순서로 질문)를 원해 되돌리고 다시 설계(`mslnk` 크레이트 추가했다가 제거). (2) 트레이 우클릭 "종료" 메뉴 추가(이슈 #28) — 지금까지 프로세스를 완전히 끌 방법이 없었음, `tray-icon`이 재수출하는 `muda`의 `Menu`/`MenuItem`/`MenuEvent` 사용, `with_menu_on_left_click(false)`로 기존 좌클릭 동작 유지(기본값이 좌클릭도 메뉴를 띄우게 돼 있어 이 옵션 없으면 기존 동작이 깨짐 — 소스 코드로 직접 확인). 실제 release 빌드로 우클릭 종료/좌클릭 상태 창 열기 둘 다 확인. (3) `packaging/windows/install.ps1`·`uninstall.ps1` 신규 작성(이슈 #29) + `INSTALL.md`로 OS별 설치 절차 정리, 릴리스 페이지 본문(`body_path`)으로 노출(패키지 안에 넣는 대신 릴리스 페이지에서 바로 보이게 해달라는 사용자 요청). **macOS Gatekeeper 실측**: 브라우저로 받은 `.app`은 quarantine 때문에 "손상되었습니다"로 막히고 ad-hoc 서명으로도 못 풀며 우회 옵션(우클릭 열기 등)도 안 뜸(로컬에서 직접 검증, 앞서 "ad-hoc 서명이면 완화된다"고 안내했던 게 틀렸음을 정정) — 이 문제는 유닉스 실행파일이 아니라 `.app`(Finder의 `LSOpenURLsWithRole` 실행 경로)일 때만 발생함을 확인. 본인 전용 배포이므로 유료 Developer ID 서명/공증 대신 `gh release download`(CLI) 다운로드로 quarantine 자체를 피하는 것으로 해결 — 실제로 CLI로 받으니 정상 실행됨을 사용자가 확인 |
| 2026-08-15 | Phase 6 마무리 — 사용자 요청으로 되돌리기가 많았던 변경사항 전체 리뷰 진행: Rust 코드는 깨끗했음(제거된 모듈 잔재 없음, clippy 경고는 이번 변경과 무관한 기존 항목 1개뿐)이지만 스크립트/문서에서 실제 결함 3개 발견해 수정 — `INSTALL.md`의 `engine/install.sh` 실행 안내에 `./` 접두어 누락(그대로 복붙하면 command not found), `install.ps1`의 "제거하려면" 안내가 소스 저장소 경로를 잘못 가리킴(실제 배포 zip은 최상위 flat 구조), `uninstall.ps1`이 실행 중인 `.exe`가 있으면 삭제 단계에서 실패한다는 안내 부재(트레이 종료 메뉴로 먼저 끄라는 안내 추가). PR #30 병합(`34340d5`) → v0.1.0 재릴리스 → 3개 OS 빌드 성공, macOS dmg 실제 마운트해 `RoosterPanel.app`+`Applications`+`engine/`이 최상위에 나란히 있는 것과 ad-hoc 서명 확인, Windows zip도 `rooster-panel.exe`+`install.ps1`+`uninstall.ps1`+`engine/`이 최상위 flat 구조인 것 확인, 릴리스 페이지 본문에 `INSTALL.md` 내용이 그대로 노출되는 것 확인 |
| 2026-08-16~17 | v0.1.0 실사용 중 발견된 버그 다수 수정(Phase 표기 없이 이슈 단위로 처리 — 진행률은 GitHub Issues가 원본): 프로세스 중복 실행 방지(PR #32, #38 — `launchctl load`/`unload`가 RunAtLoad로 뜬 자기 자신을 다시 실행/종료시키던 문제), Windows `install.ps1` 실행 정책 안내 강화(PR #39, 실제 Windows 제보자 devel0624 케이스), 우클릭 시 Windows 트레이 메뉴가 즉시 닫히던 문제(PR #40 — `TrayIconEvent::Click`을 버튼 무관하게 받던 버그), 인스톨러 스크립트명에 `panel` 명시(PR #41), 릴리스 워크플로우를 Windows 단일 잡으로 단순화(PR #43 — Ubuntu 잡의 반복적인 릴리즈 생성 레이스 컨디션 실패, macOS는 로컬 빌드로 대체). `discord-bugbot`에 `watch.sh`(터미널 상주 반복 폴링) 추가, 이 과정에서 실제 제보 3건(#35~#37)의 이슈 제목이 태그 단독 줄 케이스에서 깨지는 버그와 첨부파일 누락 버그를 같이 발견해 수정 |
| 2026-08-17 | Phase 7(오버레이 모드) 착수 — ADR-007이 범위 밖 참고용으로 남겨뒀던 "오버레이형 GUI"를 정식 Phase로 승격. 대화로 핵심 설계 결정 확정: 오버레이는 항상 위(always-on-top) + 클릭 통과(상호작용 없음, 순수 정보 표시), 즐겨찾기는 엔진 DB/API를 건드리지 않고 패널 로컬 파일로만 관리(일정/숙제 단위, wiki 정의와 일치). winit 0.30.13 소스를 직접 확인해 `WindowLevel::AlwaysOnTop`/`with_transparent`/`set_cursor_hittest`가 이미 크로스플랫폼 공개 API로 존재함을 검증(raw FFI 불필요) — ADR-009 신규 작성, `panel-req-overlay`(FR-PANEL-030/031) 신규 작성. 구현은 4개 task로 분해(즐겨찾기 로컬 저장소 → 팝업창 토글 UI → 오버레이 창 뼈대 → App 생명주기 연결) |
| 2026-08-25 | Phase 7(오버레이 모드) 완료, PR #48~#51 병합(`36a7653`): `favorites.rs`(OS별 로컬 JSON, 엔진 미접촉), 팝업창 숙제 목록에 즐겨찾기 별 아이콘 토글, `overlay_window.rs`/`overlay_ui.rs`(항상 위+투명+클릭 통과 창, 읽기 전용 렌더링), `App`에 오버레이 생명주기 연결("오버레이 표시" 체크박스, 로컬 마커 파일로 설정 유지) 구현, 이슈 #44~#47. 실사용 중 GL 컨텍스트 관련 버그 3건 발견해 같이 수정 — 창이 2개(팝업+오버레이)가 되면서 OpenGL의 "스레드당 컨텍스트 하나만 current" 제약에 처음 부딪힘: (1) 오버레이 켜면 팝업이 깜빡이며 먹통(오버레이 생성이 팝업의 current 컨텍스트를 밀어냄 → 양쪽 다 그리기 전 `is_current()` 확인 후 재활성화), (2) 즐겨찾기 토글이 열려있는 오버레이에 즉시 반영 안 됨(로컬 파일만 바꾸고 끝나 깨울 이벤트가 없었음 → `PollUpdated` 직접 전송 추가), (3) 오버레이 끄면 팝업이 깨짐(`egui_glow.destroy()`가 그 시점 실제 current였던 팝업의 GL 객체를 같은 숫자 ID 우연 일치로 잘못 지움 → 양쪽 `Drop`에서 destroy 전 자기 컨텍스트 재활성화). 전부 실제 release 빌드로 사용자가 직접 켜기/끄기 반복 확인. **PR 스택 병합 사고**: #49~#51을 main이 아니라 이전 task 브랜치를 base로 스택했는데, 각 PR이 그 base 브랜치로 병합되면서 main에는 Task 1(#48)만 반영되고 나머지는 자동으로 안 닫힘 — 스택 끝 브랜치를 main에 수동 merge, 이슈 3개 수동으로 닫아 바로잡음. 앞으로 스택 PR은 마지막에 main 병합까지 확인 필요 |
| 2026-08-25 | Phase 8(패널에서 엔진 자동 실행 관리) 착수 — 사용자 제안: "패널은 엔진을 편하게 쓰는 도구인데, 엔진 설치는 지금처럼 스크립트로 하더라도 자동 실행 켜기/끄기는 패널이 처리해야 하지 않느냐". 엔진 이슈 #29(엔진 자체 등록 서브커맨드를 반려하며 "미래 GUI가 셸 실행 권한으로 스크립트를 대체할 수 있다"고 예견한 것)와 정확히 일치하는 시나리오. 조사 중 "엔진 배포 zip의 스크립트를 shell-out" 방식은 기각 — ADR-008에 따라 `engine/` 자산은 패널 설치 매체(dmg/zip)에만 일시적으로 있어, 설치 후 몇 주 뒤 설정에서 토글할 때 그 스크립트를 찾을 방법이 없음. 대신 **패널이 엔진의 plist/unit/task 등록 로직을 자기 코드에 직접 구현**(`src/autostart/*`와 같은 패턴을 `src/engine_autostart/*`로) — ADR-010 신규 작성, `panel-req-lifecycle`에 FR-PANEL-027 추가. 엔진 저장소/ADR-005는 안 건드림(엔진은 여전히 스스로 등록 안 함). 켜기/끄기 둘 다 "등록만, 지금 실행 중인 프로세스는 안 건드림"으로 확정(패널 자신의 #31/#33 교훈 재적용) — Windows Task Scheduler의 AtLogOn 트리거는 원래도 등록 시점 실행을 안 일으켜 세 플랫폼이 자연히 일관됨. PR #54(`src/engine_autostart/{macos,windows,linux}.rs`)·#55(설정 화면 체크박스) 병합(`2bda464`), 이슈 #52~#53 자동 종료 — 이번엔 스택 안 쓰고 매 PR을 main에 바로 병합해 Phase 7의 스택 병합 사고 재발 없음. **실사용 검증**: 이 머신에 실제로 9일째 실행 중이던 엔진 LaunchAgent를 대상으로 disable→enable 왕복 테스트 — 생성된 plist가 원본과 값 전부 일치, 테스트 내내 엔진 프로세스가 전혀 안 끊김, launchctl 등록 상태도 유지 확인. release 빌드로 설정 화면 체크박스 켜기/끄기까지 실제 확인 완료 |
| 2026-08-25 | Phase 8 완료 후 v0.1.0 재릴리스(공개 `tool-rooster-wiki` 캐리어 레포에 동일 릴리스 미러링 — 비협업자인 외부 제보자 devel0624도 다운로드 가능하게, `gh release download`/`gh release view --json body`/`gh release create --target main`으로 태그·자산·본문 그대로 복제) 직후 devel0624가 새 릴리스로 즉시 재현한 실제 버그 2건 발견: 패널 `install-panel.ps1` PowerShell 파싱 에러(`TerminatorExpectedAtEndOfString`, 이슈 #56)와 엔진 `register-task.ps1` 출력 한글 깨짐(이슈 #37) — 둘 다 근본 원인이 같음: Windows PowerShell 5.1(`powershell.exe`, `pwsh.exe`와 다름)이 UTF-8 BOM 없는 `.ps1`을 시스템 레거시 코드페이지(CP949)로 잘못 해석해 문자열/중괄호 파싱까지 깨짐(파이썬으로 CP949 디코딩 재현해 원인 확정). 4개 파일(양쪽 저장소의 install/register + uninstall/unregister 스크립트) 전부에 UTF-8 BOM(`EF BB BF`) 선두 추가로 수정(패널 PR #57, 엔진 PR #38 병합). 수정을 반영하려 엔진·패널 v0.1.0을 각각 재태깅해 재릴리스(3-OS 빌드 전부 성공 확인)하고 공개 wiki 미러도 새 패널 자산으로 다시 생성 |
| 2026-08-25 | 엔진 릴리즈 워크플로우도 Windows 단일 잡으로 단순화(이슈 #39, PR #40) — 패널이 이미 Windows만 자동 배포하도록 바꿔서(#42/PR #43) 엔진의 macOS/Ubuntu CI 빌드 자산을 소비하는 곳이 없어졌음(패널 릴리스 워크플로우는 `rooster-windows-*.zip`만 받아감). macOS는 계속 로컬 빌드로 대체, 패널 쪽 다운로드 로직은 파일명 패턴이 그대로라 영향 없음 |
