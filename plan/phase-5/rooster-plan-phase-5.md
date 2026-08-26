# Phase 5 — 엔진 생명주기 (OS 서비스 등록)

**목표**: 자동시작 + 크래시 재시작을 OS 네이티브 서비스 매니저에 위임한다 ([lifecycle 아키텍처](rooster-arch-lifecycle), [ADR-005](005-lifecycle-os-native) 참조).

---

## 작업 항목

1. macOS launchd plist 작성 + 등록/해제 절차
2. Ubuntu systemd unit 작성 + 등록/해제 절차
3. Windows 서비스 등록 (Task Scheduler 또는 Windows Service)
4. `status` 커맨드에 "마지막 스케줄 체크 시각" 기반 이상 탐지 반영 확인 (프로세스는 떠 있으나 루프가 멈춘 상태 구분)
5. GitHub Actions로 3개 OS 릴리스 빌드 자동화 (이슈 #28) — Windows에 로컬 Rust 개발환경을 구성하지 않고도 실행 파일을 받아 쓰고 싶다는 요청으로 추가. 태그(`v*`) push 시 각 OS의 네이티브 러너에서 빌드해 GitHub Release에 첨부, `packaging/<os>` 스크립트들은 저장소 클론 없이 Release zip만 풀어도 동작하도록 바이너리 자동탐지 로직 추가
6. 설치 스크립트가 CLI를 PATH에 노출 (이슈 #30) — macOS에서 실제로 `install.sh`를 돌려본 뒤 `rooster status`가 command not found로 실패하는 걸 발견해서 추가. macOS는 `/usr/local/bin`에 심볼릭 링크, Windows는 사용자 PATH 환경변수에 설치 디렉터리 추가, Linux는 `~/.local/bin`이 이미 표준 경로라 PATH 미포함 시 경고만 출력

**검토했다가 되돌린 것**: 엔진이 스스로를 자동시작에 등록하는 서브커맨드/HTTP 엔드포인트(`rooster autostart enable` 등, 이슈 #29)를 한때 구현했다가 되돌렸다. CLI/데몬류 도구는 자기 자신을 등록하기보다(`pm2 startup` 같은 선례는 있지만) 패키징 스크립트나 패키지 매니저가 등록을 대신하는 쪽이 더 흔한 관례고, 이 기능의 근거였던 "미래 GUI가 서브프로세스 없이 HTTP로 재사용"도 Phase 6 GUI가 애초에 API 계약 검증용 최소 스파이크로 scope가 정해져 있어 확실한 근거가 아니었다 — 만약 GUI를 나중에 진짜로 패키징한다면(Tauri 등) 그 자체가 셸 실행 권한을 가지므로 `install.sh`를 직접 호출하면 된다. 작업 항목 1~3은 여전히 install.sh/install.ps1이 직접 등록을 담당하는 방식 그대로 유지(이후 이슈 #55에서 자동 실행 등록만 각 OS별 enable-autostart.sh/enable-autostart.ps1로 더 분리됨 — install.sh/install.ps1이 설치 중 그 스크립트를 호출하는 구조는 그대로).

---

## 완료 기준

- 3개 OS 각각에서 엔진 프로세스를 강제 종료한 뒤 OS 서비스 매니저가 자동으로 재시작하는 것을 확인
- 재부팅 시 엔진이 자동으로 기동하는 것을 확인
