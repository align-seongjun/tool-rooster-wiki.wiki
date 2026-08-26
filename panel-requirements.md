# tool-rooster-panel — requirements

> 통합 스냅샷: 세분화 원본은 [panel-requirements-index](panel-requirements-index)를 참조하세요.

## 상태 모니터링

엔진 연결 상태와 스케줄러 동작 여부를 트레이 상주 앱에서 한눈에 확인한다. `/status`/`/tasks` 폴링으로 연결 상태, 스케줄러 신선도, 임박/지남 숙제, 최근 알림 이력, 남은 시간, 새 알림 발생 시 자체 효과음까지 다룬다. → [상세](panel-req-monitoring)

## 인터랙션 (쓰기 기능)

CLI로 이미 되는 조작(완료 처리, 게임/숙제 등록)을 GUI에서도 동일하게 할 수 있게 한다 — 기존 엔진 API를 그대로 재사용하며, 필드 검증 규칙은 CLI의 `build_schedule`과 어긋나지 않게 유지한다. → [상세](panel-req-interaction)

## 트레이 상주 / 자동 실행 / 플랫폼

"가볍게 상주하며 필요할 때만 보여준다"가 1차 목표(극단적으로 낮은 유휴 메모리). 로그인 시 자동 실행(패널 자신 + 엔진 대신 등록/해제 관리), 지원 플랫폼 범위(Windows/macOS/Ubuntu, Ubuntu는 best-effort), 엔진 릴리스 자산 번들 배포까지 포함한다. → [상세](panel-req-lifecycle)

## 오버레이 모드 (즐겨찾기 상시 열람)

기존 트레이+팝업창 UI와 별개로, 즐겨찾기해둔 일정을 화면에 항상 위 + 클릭 통과로 띄우는 읽기 전용 창. 임박순 정렬 + 개수 제한, 멀티 모니터 선택까지 지원한다. → [상세](panel-req-overlay)
