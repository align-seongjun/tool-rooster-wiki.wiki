# Phase 1 — 트레이 상주 + 상태 모니터링 (읽기 전용)

**목표**: 트레이 아이콘과 온디맨드 상태 창의 기본 골격을 만들고, 연결 상태/스케줄러 신선도/임박 숙제/최근 알림을 보여준다([panel-req-monitoring](panel-req-monitoring), [panel-arch-overview](panel-arch-overview) 참조). "닫기=파괴" 창 생명주기 정책([panel-arch-window-lifecycle](panel-arch-window-lifecycle))도 이 Phase에서 검증한다.

---

## 작업 항목

1. `cargo init` + egui/eframe, `tray-icon` 의존성 추가 — 트레이 아이콘만 뜨는 최소 골격
2. 엔진 로컬 HTTP API 클라이언트 — `GET /status`, `GET /tasks` 폴링(reqwest)
3. 상태 창 UI: 연결 상태(FR-PANEL-001), 스케줄러 신선도(FR-PANEL-002), 임박/지남 숙제(FR-PANEL-003), 최근 알림(FR-PANEL-004)
4. 창 닫기=파괴 정책 구현, 유휴/활성 메모리 실측

---

## 완료 기준

- 엔진을 `serve`로 기동한 상태에서 트레이 아이콘 클릭 → 창이 뜨고 실제 엔진 데이터가 표시됨
- 스케줄러 체크 주기를 인위적으로 멈춘 상태(FR-STATUS-002 재현)에서 신선도 표시가 "정상"→"지연 의심"으로 바뀌는 것 확인
- 창을 닫은 뒤 유휴 메모리 사용량을 실측하고 이 문서(또는 [panel-arch-window-lifecycle](panel-arch-window-lifecycle))에 기록
