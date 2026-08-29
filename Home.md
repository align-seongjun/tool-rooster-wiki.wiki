# 게임 숙제 관리 유틸리티 — 문서 허브

이 위키는 Rooster 제품군(엔진 + GUI 패널)의 문서를 함께 관리합니다. 각 하위 프로젝트는 독립된 git 레포·릴리즈 주기를 갖지만, 문서 인프라를 새로 만들 필요가 없다고 판단해 이 위키를 공유합니다([ADR-007](007-panel-companion-stack) 참조).

---

## rooster (엔진 + CLI + 로컬 HTTP API)

코드 저장소: [tool-rooster-engine](https://github.com/align-seongjun/tool-rooster-engine) (private)

### 읽기 순서

처음 접하는 개발자는 아래 순서를 따르세요:

1. **[용어 사전](rooster-glossary)** — 도메인·기술 용어 파악
2. **[요구사항 명세](rooster-requirements)** — 무엇을 만드는지 이해
3. **[아키텍처](rooster-architecture)** — 어떻게 설계했는지 이해
4. **[ADR](adr-index)** — 왜 이렇게 결정했는지 이해
5. **[개발 가이드라인](rooster-development-guidelines)** — 코딩 규칙 숙지
6. **[개발 계획](plan-index)** — 구현 순서와 Phase별 범위 파악
7. **[진행 상태](progress)** — 현재 어디까지 됐는지 확인

---

### 핵심 문서 (통합 스냅샷)

전체 내용을 한 파일에서 볼 수 있는 통합 문서입니다.

| 문서 | 설명 |
|------|------|
| [요구사항 명세](rooster-requirements) | 기능 요구사항 전체 |
| [아키텍처](rooster-architecture) | 기술 설계 전체 |
| [개발 가이드라인](rooster-development-guidelines) | 코딩 규칙 전체 |

### 세분화 문서 (영역별 버전 관리)

영역별로 독립 변경 이력을 추적합니다. 파일명은 날짜 없이 안정적으로 유지하고, 개정할 때도 파일을 옮기지 않고 **같은 파일을 그대로 수정**합니다 — 변경 이력은 git이 담당하고, 큰 결정이 뒤집히면 ADR의 `Superseded` 체인으로 읽습니다(아래 갱신 규칙 참고).

| 인덱스 | 영역 수 | 프리픽스 |
|--------|--------|---------|
| [requirements/index](requirements-index) | 8개 | `rooster-req-` |
| [architecture/index](architecture-index) | 6개 | `rooster-arch-` |
| [guidelines/index](guidelines-index) | 4개 | `rooster-guide-` |
| [plan/index](plan-index) | 8개 | `rooster-plan-` |

> **통합 vs 세분화**: 통합 문서는 전체를 빠르게 파악할 때, 세분화 문서는 특정 영역의 변경 이력을 추적할 때 사용합니다. **세분화 문서가 원본**이며, 통합 문서는 스냅샷입니다. 세분화 문서 변경 후 통합 문서도 갱신해야 합니다.

### 보조 문서

| 문서 | 설명 | 관리 방식 |
|------|------|----------|
| [개발 계획](plan-index) | Phase별 구현 계획 | 세분화 (Phase별 독립 파일) |
| [진행 상태](progress) | 현재 Phase, 다음 작업, 변경 로그(왜/어떻게 서술) | **가변 문서** (직접 갱신) |
| [패치노트](patch-notes) | 릴리스 시점별 사용자 체감 변경사항 요약(엔진+패널 공용) | **가변 문서** (릴리스 시 갱신) |
| [ADR 인덱스](adr-index) | 아키텍처 결정 기록 | 결정당 1파일 (불변) |
| [용어 사전](rooster-glossary) | 도메인·기술 용어 정의 | 버전 관리 (개정 시 구버전 아카이빙) |
| [환경 설정 가이드](rooster-setup) | 빌드 도구, 실행 명령어, Windows 교차 컴파일 제약 등 | 안정 문서 (필요 시 직접 갱신) |

---

## rooster-panel (트레이 상주 상태/조작 패널)

코드 저장소: [tool-rooster-panel](https://github.com/align-seongjun/tool-rooster-panel) (private) — 계획된 Phase 1~9 전부 완료, v0.1.0 릴리스 중(재릴리스 이력은 [progress.md](progress) 참조)

Rust + egui 기반, 트레이(메뉴바) 상주 + 온디맨드 창으로 엔진 상태를 확인/조작하는 경량 GUI. 극단적으로 낮은 유휴 메모리 사용량이 1차 목표라 웹뷰를 쓰지 않는다. 기존 웹 대시보드([gui-spike 아키텍처](rooster-arch-gui-spike))와는 대체 관계가 아니라 공존한다.

### 핵심 문서 (통합 스냅샷)

| 문서 | 설명 |
|------|------|
| [요구사항 명세](panel-requirements) | 기능 요구사항 전체 |
| [아키텍처](panel-architecture) | 기술 설계 전체 |

### 세분화 문서 (영역별 버전 관리)

| 인덱스 | 영역 수 | 프리픽스 |
|--------|--------|---------|
| [requirements/panel-requirements-index](panel-requirements-index) | 6개 | `panel-req-` |
| [architecture/panel-architecture-index](panel-architecture-index) | 5개 | `panel-arch-` |
| [plan/panel-plan-index](panel-plan-index) | 11개 Phase | `panel-plan-` |

읽기 순서: [ADR-007](007-panel-companion-stack) → 요구사항 인덱스 → 아키텍처 인덱스 → 계획 인덱스. `rooster-`와 파일명이 겹치지 않도록 `panel-` 프리픽스로 구분한다(GitHub Wiki가 폴더 경로 없이 파일명만으로 페이지를 식별하기 때문). 세분화 문서가 원본이며, 통합 스냅샷은 그 요약이다 — 세분화 문서 변경 후 통합 스냅샷도 갱신한다(엔진 쪽과 같은 규칙).

---

### 문서 갱신 규칙

1. **세분화 영역 변경**: 해당 파일을 그대로 수정(이동·복제 금지) → 인덱스 설명 갱신(경로가 안정적이라 보통 안 바뀜) → 통합 스냅샷 갱신
2. **ADR 추가**: `adr/` 폴더에 새 파일 생성 → `adr/adr-index.md` 목록 추가. **이미 있는 결정을 뒤집는 것이면** 이전 ADR의 상태를 `Superseded ([새 번호](...))`로 바꿔 체인을 남긴다 — 결정 변경 이력을 git 없이 읽는 창구는 이 체인 하나로 통일한다
3. **진행 상태 갱신**: `progress.md` 직접 수정 (유일한 가변 문서)
4. **개발 계획 변경**: `plan/` 해당 Phase 폴더의 파일을 그대로 수정 → `plan/plan-index.md`(패널은 `plan/panel-plan-index.md`) 갱신
5. **용어 추가/수정**: `glossary/` 폴더의 파일을 그대로 수정
