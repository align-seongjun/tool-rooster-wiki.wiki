**[Home](Home)**

**[진행 상태](progress)**

**[ADR 목록](adr-index)** (엔진/panel 공용)

## rooster (엔진)

<details>
<summary>요구사항</summary>

- [전체 개요](rooster-req-overview)
- [게임/반복 숙제 등록 및 관리](rooster-req-game-task)
- [기간 한정 일회성 이벤트](rooster-req-once-event)
- [마감 임박 알림](rooster-req-notification)
- [CLI 파일 입출력 (import/export)](rooster-req-cli-io)
- [엔진 상태 확인](rooster-req-status)
- [지원 플랫폼 범위](rooster-req-platform)
- [배포 방식](rooster-req-distribution)

</details>

<details>
<summary>아키텍처</summary>

- [전체 구조 (엔진/CLI/GUI 분리)](rooster-arch-overview)
- [언어/저장소 스택 (Rust, SQLite)](rooster-arch-tech-stack)
- [로컬 HTTP API](rooster-arch-api)
- [DB 스키마](rooster-arch-data-model)
- [엔진 생명주기 (자동시작/재시작/status)](rooster-arch-lifecycle)
- [GUI v1 (상태 대시보드)](rooster-arch-gui-spike)

</details>

<details>
<summary>가이드라인</summary>

- [Rust 코드 컨벤션](rooster-guide-rust-conventions)
- [테스트 전략](rooster-guide-testing)

</details>

<details>
<summary>개발 계획</summary>

- [Overview](rooster-plan-overview)
- [Phase 0 — 프로젝트 셋업](rooster-plan-phase-0)
- [Phase 1 — 데이터 모델 + 엔진 코어](rooster-plan-phase-1)
- [Phase 2 — 로컬 HTTP API](rooster-plan-phase-2)
- [Phase 3 — CLI 클라이언트](rooster-plan-phase-3)
- [Phase 4 — 스케줄링 + 알림](rooster-plan-phase-4)
- [Phase 5 — 엔진 생명주기 (OS 서비스 등록)](rooster-plan-phase-5)
- [Phase 6 — GUI v1 (상태 대시보드)](rooster-plan-phase-6)

</details>

<details>
<summary>기타</summary>

- [용어 사전](rooster-glossary)
- [QA 인덱스](qa-index)

</details>

---

## rooster-panel (트레이 상주 상태/조작 패널)

- [ADR-007 (기술 스택 결정)](007-panel-companion-stack)
- [ADR-008 (엔진 릴리스 번들)](008-panel-bundles-engine-release)
- [ADR-010 (엔진 자동실행 대행 — Superseded)](010-panel-manages-engine-autostart)
- [ADR-013 (번들 엔진 자식 프로세스 구동)](013-panel-spawns-bundled-engine)

<details>
<summary>요구사항</summary>

- [상태 모니터링](panel-req-monitoring)
- [인터랙션 (쓰기 기능)](panel-req-interaction)
- [트레이 상주 / 자동 실행 / 플랫폼](panel-req-lifecycle)
- [엔진 상태/제어 (패널 감독 표면)](panel-req-engine-control)
- [데이터/설정 관리 (패널 단독 완결성)](panel-req-management)
- [오버레이 모드](panel-req-overlay)
- [UI 설정 (외형)](panel-req-appearance)

</details>

<details>
<summary>아키텍처</summary>

- [전체 구조](panel-arch-overview)
- [창 생명주기 (메모리 목표)](panel-arch-window-lifecycle)
- [자동 실행 (자체 등록)](panel-arch-autostart)
- [배포 (엔진 번들 설치)](panel-arch-bundled-install)
- [엔진 구동/감독 (번들 엔진 자식 프로세스)](panel-arch-engine-supervision)

</details>

<details>
<summary>개발 계획</summary>

- [Phase 1 — 트레이 상주 + 상태 모니터링](panel-plan-phase-1)
- [Phase 2 — 인터랙션 (완료 처리 + 등록)](panel-plan-phase-2)
- [Phase 3 — 자동 실행 자체 등록](panel-plan-phase-3)
- [Phase 4 — 배포 (엔진 번들 릴리스)](panel-plan-phase-4)
- [Phase 5 — 패널 자체 macOS 앱 설치](panel-plan-phase-5)
- [Phase 6 — 배포 후 UX 정리](panel-plan-phase-6)
- [Phase 7 — 오버레이 모드](panel-plan-phase-7)
- [Phase 8 — 패널에서 엔진 자동 실행 관리](panel-plan-phase-8)
- [Phase 9 — 팝업창 탭 UX 재설계](panel-plan-phase-9)
- [Phase 10 — 엔진 embedding + 감독](panel-plan-phase-10)
- [Phase 11 — 패널 단독 완결성](panel-plan-phase-11)

</details>
