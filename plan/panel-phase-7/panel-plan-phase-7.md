# Phase 7 — 오버레이 모드 (즐겨찾기 상시 열람)

**목표**: ADR-007이 범위 밖 참고용으로 남겨뒀던 "오버레이형 GUI"를 정식 Phase로 승격한다 — 팝업창과 별개로, 즐겨찾기한 일정만 항상 위(always-on-top) + 클릭 통과로 화면에 띄운다([FR-PANEL-030](panel-req-overlay)/[FR-PANEL-031](panel-req-overlay), [ADR-009](009-panel-overlay-mode) 참조).

---

## 작업 항목 (task 단위로 순차 진행)

1. **즐겨찾기 로컬 저장소** — `favorites.rs`, OS별 설정 경로에 JSON 저장. 엔진 DB/API는 건드리지 않는다.
2. **팝업창에 즐겨찾기 토글 UI** — 숙제 목록에 별 아이콘 추가, `UiAction::ToggleFavorite`.
3. **오버레이 창 뼈대** — `overlay_window.rs`/`overlay_ui.rs`. winit `WindowLevel::AlwaysOnTop`/`with_transparent`/`set_cursor_hittest`가 이미 크로스플랫폼 공개 API로 존재함을 소스로 확인해 raw FFI 불필요.
4. **App 생명주기에 오버레이 연결** — "오버레이 표시" 체크박스, 로컬 마커 파일로 상태 유지.

## 완료 기준

- 각 항목은 이슈 #44~#47에 개별 완료 기준 기록
- macOS 실제 release 빌드로 왕복 확인: 별 아이콘 클릭 → 즐겨찾기 갱신, 오버레이 켜기/끄기, 클릭 통과, 완료 처리 후 10초 이내 오버레이 갱신
- 구현 중 창이 2개(팝업+오버레이)가 되면서 발견한 OpenGL "스레드당 컨텍스트 하나만 current" 제약 버그 3건도 같이 수정(자세한 내용은 `progress.md` 2026-08-25 항목)
