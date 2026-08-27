# ADR-012: 패키징 스크립트를 등록/자동시작/실행상태 3축으로 분리

- **상태**: Accepted
- **일자**: 2026-08-27

## 배경

엔진 이슈 #55에서 설치를 기본/알림발신자/자동실행 3단으로 쪼개며
`enable-autostart.*` / `disable-autostart.*`가 생겼다. 그런데 이 두 스크립트는
"서비스 매니저에 job을 등록하는 일(①)"과 "로그인 시 자동으로 뜨게 하는 일(②)"을
한 덩어리로 처리한다:

- macOS `enable-autostart.sh` — plist를 `RunAtLoad=true`로 작성(① + ②)
- Linux — `cp` unit + `daemon-reload` + `systemctl --user enable`(① + ②)
- Windows — `Register-ScheduledTask`에 `AtLogOn` 트리거를 박아 등록(① + ②)

그래서 "등록은 하되 로그인 자동시작은 끄고, 필요할 때 내가 켠다" 같은 상태를
스크립트로 표현할 수 없다. 또 `install`은 바이너리만 설치 위치로 복사하므로,
릴리스 zip을 풀어 설치한 뒤 그 폴더를 지우면 이후 `enable-autostart` / `uninstall`
같은 관리 스크립트를 다시 실행할 방법이 없다.

## 결정

상주 프로세스의 생명주기를 **3축**으로 나누고, 스크립트를 그 축에 맞춰 재구성한다.

| 축 | 의미 | macOS | Linux | Windows |
|----|------|-------|-------|---------|
| **① 등록(registration)** | 매니저가 job을 앎 (실행법 + 재시작 정책) | plist + `launchctl bootstrap` | systemd unit 파일 + `daemon-reload` | Scheduled Task 정의 |
| **② 자동시작(autostart)** | 로그인·부팅 시 자동 기동 | `launchctl enable`/`disable` | `systemctl --user enable`/`disable` | `AtLogOn` 트리거 `Enabled` 토글 |
| **③ 실행 상태(activation)** | 지금 이 순간 떠 있는가 | (①과 결합 — 아래) | `systemctl --user start`/`stop` | `Start`/`Stop-ScheduledTask` |

**macOS는 ①과 ③이 분리되지 않는다.** plist에 crash 재시작용 `KeepAlive`가 있으면
launchd는 그 plist가 로드되는 순간(=`bootstrap` 또는 로그인) `RunAtLoad` 값과
무관하게 프로그램을 바로 띄운다. 그래서 macOS `register-service`는 곧 실행까지
하고, "등록했지만 실행은 안 함" 상태는 launchd로 표현할 수 없다. `RunAtLoad`는
사실상 무의미하고, 로그인 자동시작(②)의 실제 게이트는 `launchctl enable/disable`
상태다 — `disable`된 서비스는 로그인 때 launchd가 로드 자체를 안 하므로 KeepAlive도
발동하지 않는다. Linux/systemd·Windows/작업 스케줄러는 등록과 실행이 별도 명령이라
3축이 완전히 분리된다.

### 4개 스크립트 (macOS/Linux `.sh`, Windows `.ps1`)

| 스크립트 | 하는 일 | 선행조건 |
|----------|---------|---------|
| `register-service` | ① 등록 (macOS는 ③ 실행까지). Linux/Windows는 stopped·autostart off | 파일이 설치 위치에 있어야 |
| `unregister-service` | ③ 중지 → ② 해제 → ① 정의 삭제 | — |
| `enable-autostart` | ② ON — macOS `launchctl enable` / Linux `systemctl --user enable` / Windows 트리거 `Enabled=$true` | `register-service` 완료 (없으면 친절한 에러) |
| `disable-autostart` | ② OFF — 대응 `disable` / 트리거 `Enabled=$false` | — |

③(Linux/Windows에서 지금 켜기/끄기)에는 전용 스크립트를 두지 않는다 — 매니저 표준
명령(`systemctl --user start|stop`, `Start|Stop-ScheduledTask`)을 `SERVICE-SETUP.md`에
명시하고, `install`의 "지금 실행?" 프롬프트가 그 명령을 호출한다. macOS는 `register`가
곧 실행이라 이 프롬프트가 없다.

### Windows 트리거 토글

Scheduled Task는 트리거가 정의에 붙어다닌다. `register-service`가 `AtLogOn`
트리거를 **비활성 상태로** 달아 등록하고, `enable/disable-autostart`가 그 트리거의
`Enabled`만 토글한다(트리거 배열을 비우는 게 `Set-ScheduledTask`로 까다로워서).

### 자족적 install

`install`은 바이너리뿐 아니라 **관리 스크립트 4종 + `uninstall` + 알림발신자
스크립트 + plist/unit 템플릿 + `rooster.env.example`**를 전부 설치 위치로 복사한다:

- macOS: `Rooster.app/Contents/Resources/scripts/` (+ 템플릿은 `Resources/`)
- Linux: `~/.local/share/rooster/scripts/` (+ `rooster.service`)
- Windows: `%LOCALAPPDATA%\Rooster\scripts\`

릴리스 폴더를 지운 뒤에도 자동시작 토글·재등록·제거가 가능해야 한다. 설치된
스크립트는 자기 위치 기준 상대경로로 바이너리·템플릿을 찾는다.

### install 프롬프트 — 3단, Q1이 게이트

```
1. 파일 배치 (항상)  : 바이너리 + 스크립트 + 템플릿 + rooster.env.example
                       + CLI 링크/PATH + 알림 발신자 등록(mac/win)
2. Q1 "서비스로 등록할까요?" (Y/n)
     n → 종료. 이후 안 물음. rooster run 포그라운드 안내 + SERVICE-SETUP.md 경로
     Y → register-service
3. Q2 "지금 바로 백그라운드로 실행할까요?" (Y/n)   [Q1=Y, Linux/Windows만]
     Y → 매니저 start 명령
     (macOS는 register-service가 곧 실행이라 이 단계 없음)
4. Q3 "로그인 시 자동 실행할까요?" (Y/n)   [Q1=Y]
     Y → enable-autostart / n → disable-autostart
     (macOS register-service가 launchctl enable 상태로 만들므로 n이면 명시적으로 꺼야 함)
```

## 검토한 대안

- **기존 2-스크립트 유지 + 옵션 플래그**: `enable-autostart --no-login` 같은 식.
  세 OS의 등록 산출물 형태가 제각각(파일/`enable` 명령/트리거)이라 플래그 하나로
  세 메커니즘을 일관되게 덮기 어렵고, "등록/자동시작"이라는 개념 구분이 스크립트
  이름에 드러나지 않는다. 4개로 나누는 편이 각 파일이 하는 일을 이름만으로
  설명한다.
- **엔진 바이너리에 `rooster service register` 등 서브커맨드 추가**: ADR-005
  ("엔진은 자기 생명주기를 OS 매니저에 위임")·엔진 이슈 #29(자기 등록 서브커맨드
  반려)와 배치된다. 등록 로직은 배포 스크립트에 두는 원칙 유지.

## 결과

- `enable-autostart.*` / `disable-autostart.*`는 이름을 유지하되 **본문이 ②축
  전용으로 재작성**된다 — 패널 `engine_autostart` 모듈(ADR-010)의 매핑이 깨지지
  않도록. 다만 패널은 여전히 plist를 `RunAtLoad=true`로 직접 쓰므로, 이 ADR 반영
  후 패널 쪽도 "register + enable-autostart" 2단계로 맞추는 후속 작업이 필요하다
  (`tool-rooster-panel` 이슈 #81).
- `install`/`uninstall`은 4개 스크립트를 조합하는 얇은 오케스트레이터가 된다.
- 새 문서 `SERVICE-SETUP.md`가 릴리스에 포함되고 설치 위치로도 복사된다 —
  "당장은 등록 안 하지만 나중에 서비스/자동시작을 켜는 법"을 OS별로 안내.
- ADR-005(위임)·ADR-010(패널이 ②축 관리)의 결정은 그대로 유효하다. 이 ADR은
  "배포 스크립트가 그 위임을 어떤 단위로 노출하는가"만 바꾼다.

## 관련 문서

- [ADR-005: 엔진 생명주기 OS 네이티브 서비스 매니저 위임](005-lifecycle-os-native)
- [ADR-010: 패널이 엔진의 로그인 시 자동 실행 등록을 대신 관리](010-panel-manages-engine-autostart) — 이 ADR의 ②축을 패널이 GUI로 토글하는 부분. 패널 `engine_autostart`를 register/enable 2단계로 맞추는 후속 필요
- [엔진 생명주기 상세](rooster-arch-lifecycle)
