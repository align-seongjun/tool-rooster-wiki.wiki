# tool-rooster-panel — architecture

> 통합 스냅샷: 세분화 원본은 [panel-architecture-index](panel-architecture-index)를 참조하세요.

## 전체 구조

엔진의 로컬 HTTP API를 소비하는 세 번째 클라이언트(CLI, 웹 대시보드에 이어). 트레이 아이콘 프로세스(항상 상주) + 온디맨드 상태 창(클릭 시에만 생성) 2개 구성 요소. 웹뷰 없이 egui(glow 백엔드)로 렌더링하고, winit 이벤트 루프를 앱이 직접 소유한다(`eframe::run_native` 대신 — macOS 트레이 아이콘 렌더링에 네이티브 이벤트 루프가 필수라 확인됨). → [상세](panel-arch-overview)

## 창 생명주기 (메모리 목표)

극단적으로 낮은 유휴 메모리 사용량이 1차 목표. "닫기 = 파괴"(숨기지 않음) 정책으로 달성 — 트레이 아이콘 클릭 시 창을 처음부터 새로 만든다. 실측 결과 `ps` RSS는 안 줄어들어도 실제 누수는 0바이트(`leaks` 도구로 확인, 재사용 대기 페이지가 RSS를 부풀려 보임). → [상세](panel-arch-window-lifecycle)

## 자동 실행 (자체 등록)

로그인 시 자동 실행 등록을 앱 바이너리 자신이 담당(설정 화면 체크박스가 트리거) — macOS는 LaunchAgent plist, Windows는 레지스트리 `Run` 키, Ubuntu는 XDG 자동시작(best-effort). **엔진의 자동 실행은 별도 체크박스가 아니다** — 엔진 생명주기 = 패널 생명주기이므로(ADR-013), 패널이 뜨면 엔진이 뜨고 패널이 자동 실행되면 엔진도 따라온다. (ADR-010의 `engine_autostart` 별도 등록 메커니즘은 폐기.) → [상세](panel-arch-autostart)

## 엔진 구동/감독 (번들 엔진 자식 프로세스)

패널 사용자는 `panel.exe`(또는 `RoosterPanel.app`)만 실행하면 된다 — 패널이 번들된 `rooster-engine`을 자식 프로세스로 구동·감독한다(ADR-013). 시작 시 고정 포트 `/status`에 응답이 있으면 attach(사용자의 standalone일 수 있음), 없으면 spawn. spawn한 경우만 감독(backoff 재기동, readiness 폴링, 트레이 종료 시 함께 teardown). 고아 방지 3중 방어(엔진 `--parent-pid` self-exit, 패널 상태파일, Windows Job Object). DB는 standalone 엔진과 `rooster.db` 공유, 엔진 프로세스는 시스템에 동시 하나. standalone `rooster`(CLI) 경로는 불변. → [상세](panel-arch-engine-supervision)

## 배포 (엔진 번들 설치)

패널 릴리스 자산 하나만 받아도 엔진이 같이 들어오도록 릴리스 패키징 단계에서 엔진 바이너리를 함께 담는다(ADR-008). **패널 사용자 경로에서는 엔진 설치 스크립트를 쓰지 않는다** — 패널이 번들된 `rooster-engine` 바이너리를 직접 자식 프로세스로 exec한다(ADR-013). 설치 스크립트/서비스 등록은 standalone `rooster`를 따로 받는 CLI 사용자만의 경로로 남는다. 릴리스 CI는 Windows 단일 잡(2026-08-17~)이고, 엔진·패널 릴리스 주기는 분리돼 있어(2026-08-26~) 패널에 번들된 엔진이 항상 최신은 아니다. → [상세](panel-arch-bundled-install)
