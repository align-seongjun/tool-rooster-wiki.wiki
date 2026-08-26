# 환경 설정 가이드

> 최초 작성일: 2026-08-26

엔진(`tool-rooster-engine`)과 패널(`tool-rooster-panel`) 둘 다 적용되는 공통 절차입니다. 저장소별 특이사항은 각 하위 절에 따로 표시합니다.

## 사전 준비

- Rust(edition 2024 대응 툴체인 — 이 프로젝트는 1.97.1로 개발/검증됨). `rust-toolchain.toml`로 버전을 고정하지 않으므로 `rustup update stable`로 최신 stable을 받으면 충분합니다.
- **패널만 추가로 필요**: 트레이 아이콘/GUI 의존성(`tray-icon`, `egui_glow`) 때문에 Linux에서는 GTK 개발 헤더(`libgtk-3-dev libayatana-appindicator3-dev libxdo-dev`)가 있어야 빌드된다(CI에서 이 패키지들로 실제 해결한 이력 있음, `tool-rooster-panel` PR #20 참조). macOS/Windows는 추가 시스템 의존성 없음.

## 클론 및 빌드

```bash
git clone https://github.com/align-seongjun/tool-rooster-engine.git   # 또는 tool-rooster-panel
cd tool-rooster-engine
cargo build --release
```

## 실행

- 엔진: `cargo run --release -- serve` (기본 포트는 `ROOSTER_PORT` 환경변수로 오버라이드 가능, `src/api/mod.rs::resolve_port` 참조)
- 패널: `cargo run --release` — 엔진이 먼저 떠 있어야 연결됨(둘 다 로컬에서 각자 별도 터미널로 실행)

## Lint / 정적 분석

```bash
cargo clippy --release
```

0 경고를 목표로 한다 — 새 경고가 생기면 이번 변경과 무관한 기존 경고인지 먼저 확인한다(`git stash`로 변경분을 떼고 재실행 비교).

## 테스트

```bash
cargo test --release
```

엔진은 SQLite 기반 로직(games/tasks/completions/scheduler)의 유닛 테스트가 많고, 패널은 로컬 설정 파일 read/write류(favorites, notify_sound 등)와 순수 계산 로직(remaining_minutes/format_remaining 등) 위주로 테스트한다 — GUI 렌더링 자체는 자동 테스트 대상이 아니라 실제 release 빌드로 수동 확인한다(`~/agent-rules/RULES.md` Code Quality Standards 참조).

## Windows 교차 컴파일 관련 제약 (macOS에서 개발 시)

이 프로젝트는 macOS에서 개발되고 있어 Windows 전용 코드(`#[cfg(target_os = "windows")]`)를 직접 빌드해 확인할 수 없는 경우가 잦다. `rustup target add x86_64-pc-windows-gnu`로 타겟은 추가할 수 있지만, 엔진은 `rusqlite`(bundled)가 `x86_64-w64-mingw32-gcc`를 요구해 이 타겟으로 전체 저장소를 빌드하는 게 막혀있다(패널은 GUI 의존성 때문에 비슷하거나 더 심한 제약). Windows 전용 코드만 검증하고 싶으면, 그 모듈만 최소 의존성으로 떼어낸 임시 크레이트를 만들어 `cargo check --target x86_64-pc-windows-gnu`로 교차 검증한다(엔진 이슈 #43/#50 수정 때 실제로 쓴 방법 — `windows-sys` API 시그니처/피처 플래그 오타를 이 방식으로 실행 없이 잡을 수 있다). 그래도 실제 동작(창이 뜨는지, 알림이 나는지 등)은 Windows 실기 확인이 필요하다.
