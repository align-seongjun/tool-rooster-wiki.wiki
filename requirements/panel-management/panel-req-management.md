# 데이터/설정 관리 (패널 단독 완결성)

## 개요

패널이 특정 사용자 부류의 유일한 표면이 되므로([ADR-013](013-panel-spawns-bundled-engine)), 지금까지 CLI(`rooster config`/`export`, task·game 서브커맨드)나 로그 파일 직접 열람에만 있던 능력을 패널이 흡수한다. 목표는 "패널만으로 일상 운용이 완결되는 것"이다.

## 기능 요구사항

### FR-PANEL-050: `rooster.env` 설정 뷰/편집
- **우선순위**: P2
- **설명**: 설정 화면에서 엔진 튜닝 값(`port` / `schedule_check_interval_secs` / `db_path` / `log_level`, [config 병합](rooster-arch-overview))을 보고 편집한다. **`port`·`db_path` 편집은 신중히 다룬다** — 두 값은 패널의 attach/spawn 판정과 공유 DB 불변식([panel-arch-engine-supervision](panel-arch-engine-supervision))에 직결된다. 변경 시 엔진 재기동이 필요하다는 안내와 확인을 거치고, 변경 후 패널이 새 값으로 다시 attach/spawn한다. `schedule_check_interval_secs`·`log_level`은 자유롭게 편집.
- **수용 기준**: 설정 화면에서 `log_level`을 바꾸고 엔진을 재기동하면 새 레벨이 반영된다. `port`를 바꾸면 경고·확인 후 패널이 새 포트로 엔진을 다시 띄우고 정상 연결된다.

### FR-PANEL-051: 내보내기 / 가져오기
- **우선순위**: P2
- **설명**: CLI `rooster export`([cli-io](rooster-req-cli-io))에 대응하는 "내보내기" 동작을 패널에 둔다 — 게임/숙제/완료 이력을 파일로 저장. 가능하면 그 파일을 다시 읽어들이는 "가져오기"도 제공한다(엔진 import 기능 범위에 맞춰).
- **수용 기준**: "내보내기"로 저장한 파일에 현재 등록된 게임·숙제가 모두 들어 있다. devel0624가 CLI로 하던 백업 흐름을 패널 사용자가 UI만으로 할 수 있다.

### FR-PANEL-052: 게임/숙제 편집·삭제 및 완료 이력 조회
- **우선순위**: P1
- **설명**: [FR-PANEL-010 계열](panel-req-interaction)이 등록·완료 처리까지만 다루므로, 기존 게임/숙제의 **편집**(마감·주기·`notify-before` 등 수정)과 **삭제**, 그리고 특정 숙제의 **완료 이력 조회**를 추가한다. 검증 규칙은 CLI `build_schedule`과 어긋나지 않게 유지([panel-req-interaction](panel-req-interaction)와 동일 원칙).
- **수용 기준**: 등록된 숙제의 마감 시각을 바꾸면 다음 알림 판정에 반영된다. 숙제를 삭제하면 목록과 스케줄에서 사라진다. 완료 이력 보기에서 해당 숙제의 과거 완료 시각들이 표시된다.

### FR-PANEL-053: 진단 (로그·데이터 접근)
- **우선순위**: P2
- **설명**: 버그 리포트(discord-bugbot / 외부 제보자 흐름)를 패널 사용자도 낼 수 있도록 — "엔진 로그 열기"(OS별 로그 위치, [Windows는 `rooster.log`](rooster-arch-lifecycle)), "데이터 폴더 열기"(`rooster.db` 위치), "진단 정보 복사"(엔진 버전·패널 버전·OS·연결 모드·마지막 스케줄 체크·최근 에러를 한 덩어리로 클립보드에).
- **수용 기준**: "엔진 로그 열기"가 실제 로그 파일/디렉토리를 연다. "진단 정보 복사"의 결과를 그대로 이슈에 붙이면 환경 파악에 필요한 항목이 다 들어 있다.

## 관련 문서

- [ADR-013: 패널이 번들 엔진을 자식 프로세스로 구동](013-panel-spawns-bundled-engine)
- [panel-req-interaction](panel-req-interaction) — 등록·완료 처리(이 영역이 편집·삭제·이력으로 확장)
- [rooster-req-cli-io](rooster-req-cli-io) — `export`/`import` 대응
- [rooster-arch-lifecycle](rooster-arch-lifecycle) — 로그 위치
