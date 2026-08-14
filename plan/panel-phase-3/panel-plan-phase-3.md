# Phase 3 — 자동 실행 자체 등록

**목표**: 로그인 시 자동 실행을 앱 자체가 등록/해제하도록 구현한다([panel-req-lifecycle](panel-req-lifecycle), [panel-arch-autostart](panel-arch-autostart) 참조).

---

## 작업 항목

1. macOS: LaunchAgent plist 작성 + 등록/해제 로직(앱 바이너리 내장)
2. Windows: 시작 프로그램 등록/해제 로직(레지스트리 `Run` 키 또는 시작 프로그램 폴더 — 구현 시 확정)
3. Ubuntu: XDG autostart(`~/.config/autostart/*.desktop`) 등록/해제 로직(best-effort)
4. 설정 화면에 자동 실행 체크박스 추가, 위 로직과 연결

---

## 완료 기준

- Windows/macOS 각각에서 체크박스를 켜고 재로그인하면 트레이 앱이 자동으로 뜨는 것을 확인, 끄면 안 뜨는 것도 확인
- Ubuntu는 best-effort — 표준 절차(XDG autostart)로 구현하되 데스크톱 환경별 편차는 알려진 제약으로 남김
