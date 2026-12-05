# AuraCopy CHANGELOG

## v1.1.0 (2026-12-05)

- GUI 접근성(신규): Windows **고대비 모드**에서 시스템 색으로 전환하고 `WM_SETTINGCHANGE`에서 재평가, 상태줄 변경 8곳에 **스크린 리더 알림**(`NotifyWinEvent`), 진행률을 **10% 단위 값**으로 노출(`EVENT_OBJECT_VALUECHANGE`).
- 테스트 오버라이드 `AURACOPY_FORCE_HIGH_CONTRAST=1` — 릴리스 하네스가 고대비 렌더를 **수치로 단언**(어두운 배경 >= 50% · 밝은 전경 >= 0.5%).
- CLI/NDJSON 계약 v1·기본값·재개/저널/세션 파일 스키마 **변경 없음**(표시 계층만 변경, 1.0.x와 상호 호환).
- 릴리스 도구: `release_auracopy.ps1` 오케스트레이터(패키징 후 재서명 차단·`SHA256SUMS` 재계산 대조), 게시 자산 `.cer` 지문 검증.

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
