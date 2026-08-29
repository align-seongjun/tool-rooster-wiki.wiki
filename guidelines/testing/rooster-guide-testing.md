# 테스트 전략

## 커밋 단위 테스트

- 각 Phase의 최소 커밋 단위마다 `cargo test`로 유닛 테스트를 통과시킨다.
- DB 접근 로직(`games`/`tasks`/`completions` CRUD)은 인메모리 SQLite 또는 임시 파일 DB로 테스트한다 — 실제 프로덕션 DB 파일을 테스트에서 건드리지 않는다.

## API 계층 테스트

- 로컬 HTTP API(axum) 핸들러는 테스트용 서버 인스턴스에 실제 HTTP 요청(또는 axum의 `oneshot` 테스트 유틸)을 보내 응답을 검증한다 — 라우팅 로직만 목으로 우회하지 않는다.

## 기능 완성 단위 검증

- 기능이 의존하는 가장 깊은 유저 시나리오(골든 패스)까지 실제로 구동해서 확인한다. 예: "숙제 등록 → 마감 임박 시점 도달 → 알림 발송"처럼 여러 상태 전이를 거쳐야 결과가 나오는 기능은, 개별 컴포넌트 테스트만으로 완료 처리하지 않고 자동화 스크립트로 전체 흐름의 최종 결과(실제 알림 발송)까지 관찰한다.

## 패널 UI 테스트 (egui)

`RULES.md` 5장은 "새 UI 컴포넌트는 상호작용 테스트 없이 완료로 보지 않는다"를 요구하고, 프레임워크별 방법은 여기에 남기도록 한다. egui는 즉시 모드(immediate mode)라 웹/Flutter처럼 **유지되는 위젯 트리를 조회할 수 없다** — `document.querySelector`나 `find.byType`에 해당하는 것이 없고, 매 프레임 그리기 함수가 처음부터 다시 실행된다. 그래서 "렌더된 것을 찾아서 클릭한다"가 아니라 **판단 로직을 그리기 함수 밖으로 빼내 그 함수를 직접 테스트하는** 방식을 쓴다.

### 원칙: 그리기와 판단을 분리한다

`ui.button(...)`/`ui.label(...)` 호출과 **무엇을 보여줄지·무엇을 보낼지 결정하는 로직**을 같은 함수에 두지 않는다. 후자를 `&egui::Ui`를 받지 않는 순수 함수로 빼면 그대로 `#[test]` 대상이 된다.

`src/ui/`의 실제 사례:

| 함수 | 빠져나온 판단 | 테스트가 잡는 회귀 |
|------|-------------|------------------|
| `tasks_tab::visible_tasks(tasks, show_completed, filter, game)` | 목록에 무엇이 보이는가 | 완료분 숨김 기본값, 게임/검색어 필터 조합 |
| `registration_tab::build_schedule(state)` ↔ `parse_schedule_into(...)` | 폼 입력 → 엔진에 보낼 스케줄 문자열 | 주기 타입별 왕복(roundtrip)이 원본을 보존하는지 |
| `registration_tab::relative_deadline` / `remaining_between` | 날짜·시간 입력과 "남은 시간" 표기의 상호 변환 | 두 표현이 서로의 역함수인지 |
| `engine_section::version_skew_note(engine_version, expected)` | 버전 불일치 경고를 띄울지 | 패치 차이는 무시하고 major/minor 차이에만 반응하는지 |

### 무엇을 테스트로 남기는가

- **왕복 테스트를 우선한다**: 폼처럼 "입력 → 직렬화 → 역직렬화 → 입력"이 성립해야 하는 곳은 왕복이 깨지는 순간이 곧 사용자 데이터 손실이다. `registration_tab`의 `roundtrip_*` 테스트 5종이 이 형태다.
- **경계값을 넣는다**: `days_in_month_handles_leap_and_lengths`처럼 윤년·월말은 반드시 케이스로 남긴다.
- **콜백 인자를 검증한다**: 버튼이 눌렸을 때 엔진에 보낼 값이 있으면, 그 값을 만드는 함수를 분리해 테스트한다 — 버튼 자체를 누르는 테스트는 egui에서 비용 대비 효과가 낮다.

### 여기서 멈추지 않는 부분

위 방식은 판단 로직의 회귀만 잡는다. **실제로 그려지는지, 눌리는지는 여전히 수동 확인 대상이다** — 릴리스 단위 QA 체크리스트(`qa/`)가 그 몫을 맡는다. `egui_kittest` 같은 공식 하네스를 도입하면 이 간극을 좁힐 수 있으나 현재는 채택하지 않았다.

> 참고: Phase 0의 정적 HTML+JS GUI 스파이크는 [ADR-007](007-panel-companion-stack)로 egui 패널이 채택되면서 폐기됐다. 위 규칙은 그 스파이크가 아니라 `tool-rooster-panel`의 `src/ui/`를 대상으로 한다.

## 제약사항

- 크로스 플랫폼(Windows/macOS/Ubuntu) 전체 자동 CI는 후순위 — 초기에는 개발 머신(macOS) 기준으로 검증하고, 플랫폼별 서비스 등록(launchd/systemd/Task Scheduler) 등은 각 Phase에서 수동 확인한다.
