# ADR 인덱스

아키텍처 결정 기록입니다. 각 ADR은 불변이며, 결정을 번복할 경우 새 ADR을 작성합니다.

| # | 제목 | 상태 | 일자 |
|---|------|------|------|
| [001](001-single-binary) | 엔진/CLI 단일 바이너리 통합 | Accepted | 2026-08-13 |
| [002](002-engine-language-rust) | 엔진 언어 Rust 선택 | Accepted | 2026-08-13 |
| [003](003-storage-sqlite) | 데이터 저장소 SQLite 선택 | Accepted | 2026-08-13 |
| [004](004-local-http-api) | 엔진-클라이언트 통신 로컬 HTTP API 채택 | Accepted | 2026-08-13 |
| [005](005-lifecycle-os-native) | 엔진 생명주기 OS 네이티브 서비스 매니저 위임 | Accepted | 2026-08-13 |
| [006](006-notification-crate) | OS 네이티브 알림 크레이트 `notify-rust` 채택 | Accepted | 2026-08-14 |
| [007](007-panel-companion-stack) | GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정 | Accepted | 2026-08-14 |
| [008](008-panel-bundles-engine-release) | 패널 릴리스에 엔진 릴리스 자산을 번들 | Accepted | 2026-08-14 |
| [009](009-panel-overlay-mode) | 패널 오버레이 모드 — 동작 방식 및 즐겨찾기 저장 위치 | Accepted | 2026-08-17 |
| [010](010-panel-manages-engine-autostart) | 패널이 엔진의 로그인 시 자동 실행 등록을 대신 관리 | Superseded ([013](013-panel-spawns-bundled-engine)) | 2026-08-25 |
| [011](011-panel-popup-tab-navigation) | 패널 팝업창을 탭 3개(숙제/등록/설정)로 재구성 | Accepted | 2026-08-26 |
| [012](012-service-scripts-three-axis) | 패키징 스크립트를 등록/자동시작/실행상태 3축으로 분리 | Accepted | 2026-08-27 |
| [013](013-panel-spawns-bundled-engine) | 패널이 번들 엔진을 자식 프로세스로 구동 (ADR-007·008·010 개정) | Accepted | 2026-08-28 |
