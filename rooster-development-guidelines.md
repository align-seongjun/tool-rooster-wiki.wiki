# rooster — development-guidelines

> 통합 스냅샷: 세분화 원본은 해당 영역의 index를 참조하세요.

## Rust 코드 컨벤션

`cargo build`/`clippy`/`fmt` 경고 0개 목표. 엔진/CLI 로직은 단일 바이너리 안에서 분리. 에러 처리는 외부 경계(입력/파일/DB/HTTP)에서만, `unwrap()`은 지양. → [상세](rooster-guide-rust-conventions)

## 테스트 전략

커밋 단위는 `cargo test`로 검증(DB는 인메모리/임시 파일 사용). API는 실제 HTTP 요청으로 검증. 여러 상태 전이가 필요한 기능(등록→알림 발송 등)은 골든 패스 전체를 자동화 스크립트로 구동해 확인. 패널 UI(egui)는 즉시 모드라 위젯 트리를 조회할 수 없으므로, 판단 로직을 그리기 함수 밖 순수 함수로 빼내 그것을 테스트한다(필터·폼 왕복·버전 비교 등). → [상세](rooster-guide-testing)
