# AuraCopy CHANGELOG

## v1.0.2 (2026-12-04)

- GUI P0 수정: 모니터 간 DPI 변경 시 재레이아웃, owner-draw 버튼 포커스 표시, Tab 이동(`IsDialogMessageW`) 복원.
- 계약 v1 변경 없음.

## v1.0.1 (2026-12-04)

- 소형 파일 대량 복사(500개 이상·평균 1 MiB 미만)에서 ADS 보존 중이면 완료 로그에 `--no-preserve-ads` 안내 1줄 추가(동작 불변).
- 릴리스 자산 검증 하네스 추가(게시 자산 ↔ `SHA256SUMS.txt`·서명 대조).
- v1.0.0 단독 EXE 자산 해시 불일치 교정(재업로드).
- CLI 계약 v1 변경 없음.

## v1.0.0 (2026-12-04)

- 첫 LTS 릴리스. CLI 계약 v1 동결(종료 코드 0/1/2/3, NDJSON 이벤트), 무인 실행(`--job`/`--summary`/`--log-dir`/`--notify`), ADS/DACL 보존, 재개 저널, 단일 인스턴스, OLE 드래그 앤 드롭.
