# Phase 4 — 배포 (엔진 번들 릴리스)

**목표**: 패널 릴리스 자산 하나만 받아도 엔진까지 설치할 수 있게 한다([FR-PANEL-023](panel-req-lifecycle), [panel-arch-bundled-install](panel-arch-bundled-install), [ADR-008](008-panel-bundles-engine-release) 참조). 배포 대상은 본인 전용 — 두 레포 모두 private 그대로 유지하고, GitHub 인증(PAT/`gh` CLI 로그인)으로 본인만 릴리스 자산을 받는다.

---

## 작업 항목

1. `tool-rooster-engine` Releases를 읽을 수 있는 PAT를 발급해 `tool-rooster-panel` 레포 시크릿(`ENGINE_REPO_PAT`)으로 등록 — **사용자가 GitHub UI에서 직접 처리**(에이전트가 대신 발급할 수 없음)
2. 패널 GitHub Actions 릴리스 워크플로우 추가 — `v*` 태그 트리거, 3-OS 매트릭스(엔진의 `release.yml`과 동일 구조), 각 잡에서 패널 빌드 후 같은 OS용 엔진 릴리스 자산을 받아 `engine/`에 넣고 하나의 zip/tar.gz으로 첨부
3. 설정 화면에 "엔진 설치" 버튼 추가 — `engine/install.sh`(또는 `.ps1`) 실행, 표준출력/에러를 화면에 노출
4. 실제 태그(`v0.1.0`) 릴리스 후 왕복 검증 — 엔진 미설치 환경에서 패널 zip만으로 설치까지 완료되는지 확인

## 완료 기준

- macOS에서: 엔진이 설치 안 된 상태에서 패널 릴리스 zip을 받아 실행 → "엔진 설치" 버튼 클릭 → 엔진이 LaunchAgent로 등록되고 `/status`가 응답하는 것까지 확인
- Windows: 사용자가 추후 직접 확인 예정(알려진 범위 밖으로 남김 — [panel-plan-phase-3](panel-plan-phase-3)의 Windows 자동 실행 실기 확인과 함께 진행 가능)
- Ubuntu: best-effort — 릴리스 자산이 만들어지는 것까지만 CI로 확인, 실기 설치 확인은 범위 밖
