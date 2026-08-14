# Phase 2 — 인터랙션 (완료 처리 + 게임/숙제 등록)

**목표**: 트레이 앱을 순수 열람 수단에서 CLI 기능을 편의상 재현하는 도구로 확장한다([panel-req-interaction](panel-req-interaction) 참조) — CLI가 계속 모든 핵심 로직을 담당하는 완전한 인터페이스라는 전제는 그대로 두고, GUI는 그 위의 편의 레이어로 기능을 넓힌다.

---

## 작업 항목

1. 상태 창의 숙제 목록에 완료 처리 버튼/제스처 추가, `POST /tasks/{id}/done` 연동(FR-PANEL-010)
2. 게임 등록 폼, `POST /games` 연동(FR-PANEL-011)
3. 숙제 등록 폼 — 주기(`daily`/`weekly`/`monthly`/`once`) 선택에 따라 조건부 필드(요일/일자/시각 또는 마감 시각) 노출, CLI `build_schedule`과 동일한 검증 규칙 적용, `POST /tasks` 연동(FR-PANEL-012)

---

## 완료 기준

- 트레이 앱에서 숙제를 완료 처리하면 CLI `rooster list`에서도 동일하게 완료 상태로 조회됨(왕복 검증)
- 트레이 앱에서 게임/숙제를 등록하면 CLI `rooster game list`/`rooster list`에서도 동일하게 조회됨(왕복 검증)
- 주기별로 필요한 필드만 나타나고, 필수 필드 누락 시 등록 전에 오류가 표시됨
