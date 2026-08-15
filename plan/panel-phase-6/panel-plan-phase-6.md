# Phase 6 — 배포 후 UX 정리

**목표**: v0.1.0 macOS 실사(사용자 직접 진행) 중 발견한 문제들을 해결한다 — 사전에 통째로 계획하지 않고 대화 중 하나씩 드러난 순서대로 이슈를 등록해 진행했다([FR-PANEL-023](panel-req-lifecycle) 개정, [FR-PANEL-025](panel-req-lifecycle), [FR-PANEL-026](panel-req-lifecycle) 참조).

---

## 작업 항목

1. **엔진 설치를 패널에서 분리** — engine_install.rs/"엔진 설치" 버튼 제거, "연결 안 됨" 상태에 안내 텍스트만. macOS `engine/` 자산을 `.app` 밖(dmg 최상위)으로 이동. ad-hoc 서명 추가(효과는 제한적 — 실측 결과 참조)
2. **트레이 우클릭 종료 메뉴** — 지금까지 앱을 완전히 끌 방법이 없었음
3. **Windows install.ps1** — 대화형 설치 스크립트(경로/자동 실행/바탕화면 바로가기), `uninstall.ps1` 짝, `INSTALL.md`로 OS별 설치 절차 정리(릴리스 페이지 본문에도 노출)

## 완료 기준

- 각 항목은 이슈 #27~#29에 개별 완료 기준 기록
- macOS는 실제 dmg 재현 + 로컬 검증 완료. Windows는 스크립트 리뷰까지 — 사용자가 추후 실기 확인
