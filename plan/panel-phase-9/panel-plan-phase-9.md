# Phase 9 — 팝업창 탭 UX 재설계

**목표**: 팝업창 하나에 6개 섹션이 세로 스크롤로 이어져 있어 설정까지 가려면 스크롤을 한참 내려야 했던 문제를, 탭 3개(숙제/등록/설정)로 재구성해 해결한다([ADR-011](011-panel-popup-tab-navigation) 참조).

---

## 작업 항목

1. **탭 구조 도입** — `SelectedTab` enum(`Tasks`(기본)/`Registration`/`Settings`), `ui.rs::draw()`를 `draw_tasks_tab`/`draw_registration_tab`/`draw_settings_tab` 세 함수로 분리. 연결 상태 표시줄은 탭 밖에 항상 노출. 로직 변경 없이 이동만 — `window.rs`/`main.rs` 인터페이스 불변.

## 완료 기준

- 이슈 #66에 완료 기준 기록
- `cargo build`/`clippy`/`test` 전부 클린(새 경고 없음, 기존 13개 테스트 통과)
- 사용자가 실제 release 빌드로 탭 3개 클릭 전환, 엔진 연결/미연결 각각에서 "숙제"/"등록" 탭 안내 메시지, "설정" 탭은 미연결에서도 정상 동작 확인
- 팝업창을 여러 파일/모듈로 쪼개는 코드 정리는 이번 범위 밖(사용자가 다음 배치로 미루기로 함) — 후속 작업으로 남겨둠
