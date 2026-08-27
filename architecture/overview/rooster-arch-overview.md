# 전체 구조 (엔진/CLI/GUI 분리)

## 개요

Rust 스케줄러 엔진을 백그라운드 프로세스로 상주시키고 로컬 API를 제공한다. CLI와 GUI는 둘 다 그 API를 호출하는 클라이언트로 분리한다.

## 결정 사항

- **엔진/클라이언트 분리**: 평소엔 GUI를 띄우지 않고 엔진만 상주 — 메모리 절약의 핵심은 "연산 분리" 자체가 아니라 **무거운 GUI를 상시 띄워둘 필요가 없다는 점**(엔진 자체 연산 비용은 미미함). 이전 시도(Flutter 단일 앱)는 실행이 무거워 기각.
- **단일 바이너리 + 서브커맨드**: `docker`/`dockerd` 패턴(엔진/CLI 바이너리 분리)을 검토했으나, 바이너리를 둘로 나누면 빌드/서명/배포 부담이 배가되므로 하나로 통합 — `rooster run`이 엔진 상주 모드(포그라운드, 종료는 Ctrl+C), 나머지 서브커맨드가 CLI 모드. `run`은 기동 시 stdout이 TTY면 요약 배너(버전/API 주소/DB 경로/스케줄 주기/등록 현황·다음 마감)를 보여주고, 파이프/서비스 매니저로 넘어가면 한 줄만 남긴다. 커맨드 목록은 요구사항 문서(예: [game-task](rooster-req-game-task)) 참조.
- **GUI는 세 번째 클라이언트**: 엔진 API를 재사용하는 구조라 상호작용형/오버레이형 GUI 추가 시에도 엔진 자체는 변경 불필요 ([gui-spike](rooster-arch-gui-spike) 참조).
- **설정은 `rooster.env` 외부 파일 + 우선순위 병합**: 튜닝 가능한 값(`port` / `schedule_check_interval_secs` / `db_path` / `log_level`)을 OS 설정 디렉토리(`dirs::config_dir()/rooster/rooster.env`)의 dotenv 스타일 파일로 뺀다. 해석 우선순위는 **CLI 플래그 > 환경변수 > `rooster.env` > 내장 기본값**이며, `resolve_*` 한 곳(`src/config.rs`)이 이 병합을 담당해 `run`과 CLI 클라이언트(`status` 등, 엔진 포트를 알아야 접속)가 같은 값을 본다. `run --port`/`--db`는 그 실행 한정이므로 영구 변경은 파일에 적는다. `rooster config path`(파일 경로) / `rooster config show`(적용값 + 각 값의 출처)로 확인. 짧은 커밋 해시는 `build.rs`가 심어 `rooster version`이 릴리스 태그+빌드를 함께 표시한다.

## 관련 ADR

- [ADR-001: 엔진/CLI 단일 바이너리 통합](001-single-binary)
