# 엔진 상태/제어 (패널 감독 표면)

## 개요

패널이 번들 엔진을 자식 프로세스로 구동·감독하게 되면서([ADR-013](013-panel-spawns-bundled-engine)), 감독 주체가 패널뿐이다 — 엔진이 어떤 상태인지, 지금 무엇에 연결돼 있는지를 사용자가 볼 곳도 패널뿐이다. 이 영역은 그 "감독 표면"을 요구사항으로 고정한다.

## 기능 요구사항

### FR-PANEL-040: 엔진 상태 표시
- **우선순위**: P1
- **설명**: 상태 창에서 엔진의 실행 상태를 한눈에 보여준다 — 실행 중/중단됨, 엔진 버전, 마지막 스케줄 체크 시각([status](rooster-req-status)의 핵심 필드), 구동 이후 경과(uptime). 이미 있는 `/status` 폴링([FR-PANEL-001 계열](panel-req-monitoring))에 엔진 메타를 덧붙이는 형태.
- **수용 기준**: 엔진이 정상 동작 중일 때 버전·마지막 체크 시각이 표시된다. 엔진이 죽으면(스케줄 체크가 갱신 안 됨) "응답 없음"이 눈에 띄게 표시된다.

### FR-PANEL-041: 엔진 재시작 및 실패 상태 노출
- **우선순위**: P1
- **설명**: 상태 창에 "엔진 재시작" 동작을 둔다(패널이 spawn한 경우). 감독 루프가 재기동을 시도 중이면(backoff) 그 사실을, 60초 내 5회 실패로 포기했으면([panel-arch-engine-supervision](panel-arch-engine-supervision)) "엔진을 시작할 수 없습니다"와 "로그 열기"([FR-PANEL-053](panel-req-management))를 표시한다.
- **수용 기준**: 엔진을 외부에서 강제 종료하면 패널이 자동 재기동하고 상태가 잠깐 "재시작 중"으로 바뀐 뒤 정상으로 돌아온다. 엔진 바이너리를 일부러 깨뜨려 계속 실패하게 만들면 포기 메시지와 로그 열기 동선이 뜬다. "엔진 재시작" 동작을 누르면 즉시 재기동을 시도한다.
- **비고**: attach 모드(사용자의 standalone에 붙은 경우)에서는 "재시작"이 그 프로세스를 죽일 위험이 있으므로 비활성화하거나 숨긴다 — "내가 spawn한 것만 내가 다룬다".

### FR-PANEL-042: 첫 실행 온보딩
- **우선순위**: P1
- **설명**: 설치 마법사가 패널로 인계한 뒤 사용자가 처음 마주하는 화면. (1) "알림을 받으려면 백그라운드에서 Rooster 엔진이 돌아야 하며, 패널을 트레이에서 완전히 종료하면 알림도 멈춘다"는 점을 1회 안내, (2) 패널 자동 실행([FR-PANEL-021](panel-req-lifecycle)) 켜기를 제안, (3) 엔진 spawn/attach 결과를 확인시켜 준다.
- **수용 기준**: 깨끗한 환경에서 패널을 처음 실행하면 온보딩이 1회 뜨고, 이후 실행에서는 안 뜬다. 온보딩에서 자동 실행 켜기를 선택하면 [FR-PANEL-021](panel-req-lifecycle)의 등록이 실제로 이뤄진다.

### FR-PANEL-043: 연결 모드 및 버전 스큐 표시
- **우선순위**: P2
- **설명**: 패널이 (a) 번들 엔진을 spawn했는지 (b) 이미 떠 있던 엔진(사용자의 standalone)에 attach했는지를 상태 창에 표시한다. attach한 엔진의 버전이 번들 엔진보다 낮으면 "연결된 엔진 vY, 이 패널은 vX 기대 — 일부 기능이 동작하지 않을 수 있음" 경고를 표시한다(패널은 그 엔진을 올릴 권한이 없다, [panel-arch-engine-supervision](panel-arch-engine-supervision)).
- **수용 기준**: standalone 엔진을 먼저 띄운 뒤 패널을 실행하면 "attach" 표시가 뜬다. standalone 엔진 없이 패널만 실행하면 "번들 엔진 실행 중" 표시가 뜬다. 구버전 엔진에 attach시키면 버전 경고가 뜬다.

## 관련 문서

- [ADR-013: 패널이 번들 엔진을 자식 프로세스로 구동](013-panel-spawns-bundled-engine)
- [panel-arch-engine-supervision](panel-arch-engine-supervision)
- [panel-req-monitoring](panel-req-monitoring) — 기존 `/status` 폴링에 얹힌다
- [rooster-req-status](rooster-req-status) — "마지막 스케줄 체크 시각" 필드
