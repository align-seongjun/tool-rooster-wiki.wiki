# ADR-010: 패널이 엔진의 로그인 시 자동 실행 등록을 대신 관리

- **상태**: Superseded by [ADR-013](013-panel-spawns-bundled-engine)
- **일자**: 2026-08-25

> **폐기 안내**: [ADR-013](013-panel-spawns-bundled-engine)에서 패널이 번들 엔진을 자식 프로세스로 구동·감독하기로 하면서, 엔진 생명주기 = 패널 생명주기가 됐다. "엔진도 로그인 시 자동 실행" 체크박스와 `src/engine_autostart/*` 모듈은 제거되고, 패널 자신의 자동 실행 체크박스([FR-PANEL-021](panel-req-lifecycle)) 하나로 통합된다. 이 ADR이 다루던 "패널이 엔진의 LaunchAgent/unit/Task를 대신 쓰고 지운다"는 메커니즘은 더 이상 쓰이지 않는다. [ADR-012](012-service-scripts-three-axis)가 남긴 후속 작업(`tool-rooster-panel` #81)도 불필요해진다.

## 배경

지금까지 엔진의 로그인 시 자동 실행은 오직 엔진 배포 스크립트(`install.sh`/`register-task.ps1`)를 사용자가 직접 실행해야만 켜지고, 끄려면 `uninstall.sh`/`unregister-task.ps1`을 실행해야 했다. 패널은 엔진을 편하게 쓰기 위한 도구인데 정작 "자동 실행 켜기/끄기" 같은 자주 바뀔 수 있는 설정은 스크립트를 다시 찾아 실행해야 한다는 게 불편하다는 지적이 있었다.

> 이후 엔진 이슈 #55에서 설치를 기본/알림발신자/자동실행 3단으로 분리하며 `enable-autostart.*`/`disable-autostart.*`(독립 재실행 가능)가 생겨, 스크립트 쪽에서도 "다시 찾아 실행해야 하는" 문제는 완화됐다. 그래도 이 ADR의 결정은 유효하다 — 패널은 GUI 체크박스로 즉시 토글하는 UX가 목적이라, 셸/PowerShell 스크립트를 별도로 찾아 실행시키는 것과는 사용자 경험이 다르다.

이건 엔진 쪽 이슈 #29(엔진이 스스로를 자동시작에 등록하는 서브커맨드를 만들었다가 반려)에서 이미 예견해뒀던 시나리오와 일치한다 — 그때 "나중에 GUI가 실제로 패키징되면 그 자체가 셸 실행 권한을 가지므로 설치 스크립트를 직접 다룰 수 있다"고 남겨뒀는데, 지금 패널이 정확히 그 상황이다.

## 결정

**패널이 엔진의 LaunchAgent plist(macOS) / systemd user unit(Linux) / Scheduled Task(Windows)를 자기 코드 안에서 직접 쓰고 지운다** — `src/autostart/{macos,windows,linux}.rs`(패널 자신의 자동 실행)와 완전히 같은 패턴을 `src/engine_autostart/{macos,windows,linux}.rs`로 한 번 더 만든다.

**엔진 배포 스크립트를 shell-out하는 방식은 기각했다** — ADR-008에 따라 엔진 자산(`engine/`)은 패널의 설치 매체(dmg/zip)에만 일시적으로 들어있다. 사용자가 패널을 설치(`.app`을 Applications로 드래그, `install-panel.ps1` 실행)하고 나면 원본 dmg/zip은 지워질 수 있고, 그 안의 `engine/enable-autostart.sh` 같은 스크립트를 몇 주 뒤 설정 화면에서 다시 찾을 방법이 없다. 반면 등록 로직 자체(plist/unit 파일 내용, 명령어)는 각 스크립트에서 그대로 가져다 쓸 수 있을 만큼 작고 안정적이다.

**엔진 저장소·바이너리·ADR-005는 전혀 안 건드린다.** 엔진은 여전히 자기 자신을 등록하지 않는다 — 패널이라는 별도 클라이언트가 설치 스크립트가 원래 만드는 것과 동일한 등록 산출물(plist/unit/task)을 대신 만들어주는 것뿐이다. ADR-005의 "OS 서비스 매니저에 위임한다"는 결정, ADR-007의 "엔진 설치는 사용자가 직접 스크립트로"라는 원칙 둘 다 유지된다 — 이번 결정은 "누가 그 등록 파일을 쓰는가"에 패널이라는 선택지가 하나 더 늘어난 것이지, 엔진의 설치/생명주기 철학을 바꾸는 게 아니다.

## 동작 방식

패널 자신의 자동 실행 관리에서 얻은 교훈(#31, #33)을 그대로 적용한다 — **등록/해제만 하고, 지금 실행 중인 엔진 프로세스는 건드리지 않는다**:

- **켜기**: plist/unit 파일만 쓴다. macOS는 `launchctl load` 호출 안 함, Linux는 `systemctl --user enable`만(`--now` 없음). Windows의 `Register-ScheduledTask`(`AtLogOn` 트리거)는 원래도 등록 시점엔 실행을 안 일으키므로 추가 조치 불필요 — 세 플랫폼 동작이 "다음 로그인부터 적용"으로 일관된다.
- **끄기**: 파일 삭제/`systemctl --user disable`/`Unregister-ScheduledTask`만 한다. macOS는 `launchctl unload` 호출 안 함(지금 실행 중인 launchd job을 죽일 위험, #33과 동일한 이유), Linux는 `--now`/`stop` 없음, Windows의 작업 해제는 이미 실행 중인 `rooster.exe` 프로세스에 영향 없음(원래 안전).

## 결과

- 패널 설정 화면에 "엔진도 로그인 시 자동 실행" 체크박스 추가(패널 자신의 체크박스와 같은 자리·패턴).
- 각 OS의 정확한 plist/unit 내용·경로·명령어는 엔진의 `packaging/{macos,linux,windows}/` 스크립트에서 그대로 옮겨온다(문자열 템플릿 수준의 작은 중복 — 스크립트를 shell-out하는 대안의 실전 제약을 감안하면 수용 가능한 트레이드오프로 판단).
- 패널이 처음으로 PowerShell을 shell-out하는 사례가 된다(Windows Scheduled Task 등록/해제에 상응하는 WinAPI가 없어 불가피).

## 관련 문서

- [ADR-005: 엔진 생명주기 OS 네이티브 서비스 매니저 위임](005-lifecycle-os-native)
- [ADR-007: GUI 패널(tool-rooster-panel) 별도 프로젝트 + 기술 스택 결정](007-panel-companion-stack) — "로그인 시 자동 실행은 앱 바이너리 자체가 등록"이 패널 자신에 대해서만 다루던 부분을 엔진까지 확장
- [ADR-008: 패널 릴리스에 엔진 릴리스 자산을 번들](008-panel-bundles-engine-release) — 이 ADR이 지적한 "엔진 자산은 설치 매체에만 일시적으로 존재" 제약이 이번 결정(스크립트 shell-out 기각)의 직접적 근거
- 엔진 이슈 #29(`tool-rooster-engine`) — "미래 GUI가 셸 실행 권한으로 설치 스크립트를 대체할 수 있다"고 예견한 원 논의
