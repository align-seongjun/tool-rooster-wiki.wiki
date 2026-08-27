# 엔진 생명주기 (자동시작/재시작/status)

## 개요

엔진의 자동시작·크래시 재시작은 OS 네이티브 서비스 매니저에 위임하고, "조용히 죽어있는" 상태를 `status` 커맨드로 능동 탐지한다.

## 생명주기 주체 — 두 경로

이 문서(그리고 [ADR-005](005-lifecycle-os-native)/[ADR-012](012-service-scripts-three-axis))가 다루는 것은 **standalone `rooster`** 경로다 — 사용자가 엔진을 직접 설치하고, 자동시작·재시작을 OS 서비스 매니저(launchd/systemd/작업 스케줄러)에 맡긴다. CLI 사용자·저메모리 사용자의 경로이며, 아래 내용 전부 유효하다.

**패널 사용자** 경로는 다르다 — 패널이 번들 엔진을 자식 프로세스로 spawn하고 직접 감독한다([ADR-013](013-panel-spawns-bundled-engine), [panel-arch-engine-supervision](panel-arch-engine-supervision)). 이 경로에서는 OS 서비스 매니저에 아무것도 등록하지 않으며, 재기동·teardown·고아 처리를 패널이 담당한다. 엔진 바이너리에는 이를 위한 협조 훅으로 `--parent-pid <PID>`(그 PID 소실 시 self-exit) 하나만 추가된다 — 이 플래그가 없으면(standalone) 엔진 동작은 종전과 완전히 동일하다.

## 결정 사항

- **자동시작 + 크래시 재시작**: 커스텀 워치독을 직접 구현하지 않고 OS 네이티브 서비스 매니저에 위임 — macOS: launchd, Ubuntu: systemd, Windows: Task Scheduler/Windows Service. 각 OS가 이미 검증된 재시작 정책을 제공하므로 자체 구현 대비 신뢰성이 높음.
- **가시성 문제 대응**: 트레이 아이콘은 "떠 있다"는 수동적 신호일 뿐이라 사용자가 놓치기 쉽다. 이 프로그램의 존재 이유가 "마감을 놓치지 않게" 하는 것인 만큼, 엔진이 조용히 죽어있는 상태가 최악의 실패 모드 → 트레이 아이콘 외에 `status` CLI 커맨드로 "마지막 정상 동작 시각"을 능동적으로 확인할 수 있게 함.
- **정상 종료(graceful shutdown)**: 상주 모드는 SIGINT(Ctrl+C)·SIGTERM을 받으면 HTTP 서버를 `with_graceful_shutdown`으로 세우고 스케줄러 루프도 같이 멈춘 뒤 **exit 0**로 끝낸다. 위임한 재시작 정책(launchd `KeepAlive{SuccessfulExit:false}`, systemd `Restart=on-failure`, 작업 스케줄러 재시작)은 모두 "0이 아닌 종료"에만 재기동하므로, 정상 종료를 exit 0로 맞추면 `systemctl --user stop`·`launchctl bootout`·`Stop-ScheduledTask`는 물론 사용자가 직접 보낸 시그널로도 되살아나지 않는다. 엔진 자체에는 별도 종료 커맨드(`rooster stop` 등)를 두지 않는다 — 포그라운드는 Ctrl+C, 서비스 등록 상태는 매니저의 stop이 곧 종료 경로다 (엔진 이슈 #67).

## 서비스 등록의 3축 (배포 스크립트 구조)

배포 스크립트는 상주 프로세스의 생명주기를 세 축으로 나눠 다룬다 ([ADR-012](012-service-scripts-three-axis)):

| 축 | 의미 | macOS | Linux | Windows |
|----|------|-------|-------|---------|
| **① 등록** | 매니저가 job을 앎 (실행법 + 재시작 정책) | plist + `launchctl bootstrap` | `~/.config/systemd/user/rooster.service` + `daemon-reload` | Scheduled Task `Rooster` |
| **② 자동시작** | 로그인·부팅 시 자동 기동 | `launchctl enable`/`disable` | `systemctl --user enable`/`disable` | `AtLogOn` 트리거 `Enabled` 토글 |
| **③ 실행 상태** | 지금 떠 있는가 | (①과 결합) | `systemctl --user start`/`stop` | `Start`/`Stop-ScheduledTask` |

**macOS는 ①·③ 결합**: plist의 crash 재시작용 `KeepAlive` 때문에 launchd는 plist가 로드되는 순간(`bootstrap`·로그인) `RunAtLoad` 값과 무관하게 프로그램을 바로 띄운다. "등록했지만 실행 안 함" 상태가 없고, ② 게이트는 `RunAtLoad`가 아니라 `launchctl enable/disable`다(`disable`이면 로그인 때 로드 자체를 안 함). Linux/Windows는 등록·실행·자동시작이 각각 별도 명령이라 3축 완전 분리.

스크립트 4종: `register-service`(① 등록 — macOS는 ③ 실행까지) / `unregister-service`(③→②→① 역순 정리) / `enable-autostart`(② ON, 선행: 등록됨) / `disable-autostart`(② OFF). Linux/Windows의 ③(지금 켜기/끄기) 전용 스크립트는 없다 — 매니저 표준 명령을 `SERVICE-SETUP.md`에 명시하고 `install`의 "지금 실행?" 프롬프트가 호출한다.

`install`은 바이너리 + 스크립트 4종 + `uninstall` + 알림발신자 스크립트 + plist/unit 템플릿 + `rooster.env.example`를 전부 설치 위치로 복사한다(자족적) — 릴리스 폴더를 지운 뒤에도 토글·재등록·제거가 가능해야 하므로. 프롬프트는 Q1 등록 게이트 → Q2 지금 실행(Linux/Windows만) → Q3 자동시작이고, Q1=n이면 이후를 건너뛰고 `rooster run` 포그라운드만 안내한다.

## 제약사항

- 3개 OS의 서비스 등록 절차(launchd plist, systemd unit, Windows 서비스 등록)는 플랫폼별로 다름 — Phase 5(엔진 생명주기)에서 각각 구현, 이후 [ADR-012](012-service-scripts-three-axis)로 스크립트를 3축에 맞춰 재구성
- **Windows는 콘솔 창 처리와 로그 위치가 다른 두 OS와 다름**: 작업 스케줄러가 콘솔 서브시스템 바이너리인 `rooster.exe`를 띄우면 Windows가 콘솔 창을 붙여주는데, 그 창이 로그인마다 떠 있고 닫으면 엔진까지 죽는다(엔진 이슈 #50). 같은 바이너리가 CLI로도 동작하므로 `windows_subsystem = "windows"`는 쓸 수 없어(CLI 출력이 통째로 사라짐), 상주 모드(`rooster run`)에서만 `FreeConsole`로 콘솔에서 분리한다. 분리하면 stdout/stderr가 갈 곳이 없어지므로 Windows에서만 로그를 파일(DB와 같은 디렉토리의 `rooster.log`, 1MB 초과 시 `.old`로 1회 회전)에 직접 쓴다. macOS/Linux는 launchd `StandardOutPath`/`StandardErrorPath`와 systemd journal이 이미 받아 적으므로 stderr 그대로 두어, 플랫폼마다 로그가 한 곳에만 있게 한다.
- `status`가 보여줄 "마지막 스케줄 체크 시각"은 프로세스 생존과 스케줄러 루프 동작을 구분하기 위한 핵심 필드 ([status 요구사항](rooster-req-status) 참조)

## 관련 ADR

- [ADR-005: 엔진 생명주기 OS 네이티브 서비스 매니저 위임](005-lifecycle-os-native)
- [ADR-012: 패키징 스크립트를 등록/자동시작/실행상태 3축으로 분리](012-service-scripts-three-axis)
