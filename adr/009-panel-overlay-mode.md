# ADR-009: 패널 오버레이 모드 — 동작 방식 및 즐겨찾기 저장 위치

- **상태**: Accepted
- **일자**: 2026-08-17

## 배경

[ADR-007](007-panel-companion-stack)이 "오버레이 모드"(읽기 전용, 화면에 항상 떠 있는 GUI)를 범위 밖 참고용 기록으로 남기며 "Phase 1~3(패널 모드)이 자리 잡은 뒤 별도 Phase로 검토한다"고 미뤄뒀다. Phase 1~6이 끝나고 v0.1.0이 실사용자 피드백까지 받은 지금, 이 모드를 Phase 7로 착수하며 그때 미정이었던 구체적 동작 방식을 확정한다.

## 결정

**오버레이 창은 항상 위(always-on-top) + 클릭 통과(click-through) + 무테두리로 뜬다.** 마우스 이벤트는 오버레이를 그대로 지나쳐 뒤 창/데스크톱에 전달된다 — 순수 정보 표시 전용이며, 완료 체크 등 상호작용은 기존 팝업창에서만 한다.

winit 0.30.13 소스(`~/.cargo/registry/.../winit-0.30.13/src/window.rs`)를 직접 확인해 필요한 세 기능이 전부 크로스플랫폼 공개 API로 이미 있음을 검증했다 — macOS AutoFill 조사 때처럼 raw FFI(objc2 등)가 추가로 필요 없다:

- `WindowAttributes::with_window_level(WindowLevel::AlwaysOnTop)` — 항상 위
- `WindowAttributes::with_transparent(true)` — 투명 배경
- `Window::set_cursor_hittest(false)` — 클릭 통과. macOS는 내부적으로 `NSWindow.setIgnoresMouseEvents`, Windows는 `WS_EX_TRANSPARENT` 확장 스타일 플래그로 구현돼 있음을 소스에서 확인. X11/Wayland 구현도 존재.

**즐겨찾기는 엔진이 아니라 패널 로컬 상태로 관리한다.** 엔진(`tool-rooster-engine`)의 SQLite 스키마/HTTP API는 건드리지 않는다 — 즐겨찾기(어떤 일정을 오버레이에 상시 띄울지)는 패널 사용자의 UI 취향일 뿐 여러 클라이언트가 공유해야 하는 도메인 데이터가 아니므로, 엔진에 `favorite` 컬럼/엔드포인트를 추가할 이유가 없다고 판단했다. 패널이 이미 폴링하는 `GET /tasks` 응답(`TaskView`)에서 로컬에 저장해둔 "즐겨찾기한 task id 집합"으로 필터링하면 충분하다.

## 결과

- 오버레이는 즐겨찾기한 일정 목록만 이름/마감/상태 정도로 나열하는 최소 렌더링 — 팝업창의 `ui.rs::draw()`와는 별개의 렌더 함수를 쓴다.
- 즐겨찾기(task id 집합)는 OS별 사용자 설정 경로에 JSON 파일로 저장한다(`favorites.rs` 신규, 기존 `autostart/{macos,windows,linux}.rs`와 같은 OS별 경로 계산 스타일 — 새 의존성 추가 없음):
  - macOS: `~/Library/Application Support/RoosterPanel/favorites.json`
  - Windows: `%LOCALAPPDATA%\RoosterPanel\favorites.json`
  - Linux: `~/.config/rooster-panel/favorites.json`
- 즐겨찾기 지정은 팝업창의 숙제 목록에서 별 아이콘 토글로 한다 — 엔진 호출이 아니라 로컬 파일만 갱신.
- 오버레이 표시 여부는 팝업창 "설정" 섹션에 체크박스로 추가(기존 "로그인 시 자동 실행"과 같은 자리) — 상태를 로컬에 저장해 다음 실행에도 유지.
- v1 오버레이 위치는 화면 우상단 코너 고정값 — 클릭 통과 특성상 드래그로 재배치가 안 되므로, 위치 커스터마이징 UI는 이번 Phase 범위 밖(필요하면 후속 Phase에서 팝업창에 코너 선택 설정을 추가하는 방식으로 검토).
- 클릭 통과이므로 상시 렌더링에 따른 유휴 저메모리 상실은 ADR-007에서 이미 예상/수용한 트레이드오프 그대로 유지 — 이번 결정으로 추가되는 비용은 없다.

## 관련 ADR

- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack) — 오버레이 모드를 처음 범위 밖 기록으로 남긴 결정
