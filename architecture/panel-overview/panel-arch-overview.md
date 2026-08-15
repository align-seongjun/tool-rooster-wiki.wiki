# 전체 구조

## 개요

`tool-rooster-panel`는 엔진의 로컬 HTTP API를 소비하는 세 번째 클라이언트(CLI, 웹 대시보드에 이어)다. 엔진과는 별도 프로세스·별도 git 저장소이며, 새 엔진 API 없이 기존 엔드포인트(`/status`, `/tasks`, `POST /tasks/{id}/done`)만으로 v1 범위를 구현한다.

## 결정 사항

- **구성 요소 2개**: (1) 트레이 아이콘 프로세스 — 항상 떠 있음, 유휴 상태에서 메모리 최소화. 좌클릭은 상태 창을 열고, 우클릭 메뉴에는 완전 종료용 "종료" 항목이 있다([FR-PANEL-025](panel-req-lifecycle)). (2) 온디맨드 상태 창 — 트레이 아이콘 클릭 시에만 생성.
- **웹 대시보드와 공존**: 대체 관계가 아니다. 웹 대시보드(엔진이 `GET /`로 직접 서빙)는 브라우저로 빠르게 확인할 때, 트레이 앱은 상시 모니터링·조작용으로 각자 역할이 다르다.
- **엔진 API 재사용**: 로컬 HTTP API(127.0.0.1 loopback)를 그대로 클라이언트로 소비한다 — [API 아키텍처](rooster-arch-api)가 "GUI도 동일 API 재사용"이라고 이미 명시한 그대로다. v1 범위(모니터링 + 완료 처리 + 게임/숙제 등록)는 기존 엔드포인트(`GET /status`, `GET /tasks`, `POST /tasks/{id}/done`, `POST /games`, `POST /tasks`)만으로 충분해 엔진 코드 변경이 필요 없다.
- **웹뷰 없음**: egui(immediate-mode, 순수 Rust 렌더링)로 UI를 그린다 — HTML/CSS/JS 자산이 없으므로 웹 대시보드(`gui/index.html`)와 코드를 공유하지 않는다([ADR-007](007-panel-companion-stack) 참조).
- **eframe 렌더링 백엔드는 glow(OpenGL), wgpu 아님**: eframe은 기본값이 wgpu인데, 이건 최신 GPU API(Vulkan/Metal/DX12) 추상화라 단순 2D 위젯 렌더링에 필요한 것보다 리소스 오버헤드가 크다. 이 프로젝트의 UI는 텍스트/리스트/버튼 수준이라 GPU 성능이 필요 없고, 극단적 저메모리 목표([FR-PANEL-020](panel-req-lifecycle))에 맞춰 더 가벼운 legacy OpenGL 백엔드(glow)를 명시적으로 선택했다(`eframe = { default-features = false, features = ["glow", ...] }`).
- **winit 이벤트 루프를 직접 소유**: `eframe::run_native`는 시작하자마자 창을 하나 만드는 걸 전제하는데, "닫기=파괴, 유휴 시 트레이 아이콘만"이라는 창 생명주기와 안 맞는다. 그래서 winit의 `EventLoop`/`ApplicationHandler`를 앱이 직접 제어하고, 트레이 아이콘 클릭 시에만 eframe 창을 생성한다. macOS는 실제로 이 방식이 아니면(단순 `sleep` 루프 등) NSStatusItem(트레이 아이콘)이 렌더링되지 않는 것을 스캐폴드 중 확인했다 — 네이티브 이벤트 루프가 실제로 돌아야 트레이 아이콘이 뜬다.

## 제약사항

- 엔진이 꺼져 있으면(포트 응답 없음) 트레이 앱은 "연결 안 됨" 상태만 보여줄 뿐 엔진을 대신 실행하지 않는다 — 엔진 생명주기 관리는 계속 OS 서비스 매니저([lifecycle](rooster-arch-lifecycle)) 몫이다.

## 관련 ADR

- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack)
