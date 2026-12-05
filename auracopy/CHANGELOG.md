# AuraCopy CHANGELOG

## v1.2.0 (2026-12-06)

- **수정: `--summary`가 `--json` 없이 0을 기록하던 결함** — 파일은 정상 복사되지만 카운터(`total_items`/`copied_items`/`elapsed_ms`)가 전부 0으로 기록되어 자동화가 "0건"으로 오판했습니다. 이제 출력 모드와 무관하게 실제 값이 기록됩니다([TS-20261206](https://github.com/gurupia/GurupiaAuraSearch/blob/main/docs/troubleshooting/TS-20261206-auracopy-summary-zeros-without-json.md)). **1.1.1 사용자 우회**: `--json`을 함께 지정하거나 종료 코드를 사용하세요.
- **개선: 크래시 리포트 운영** — 리포트에 실행 인자(`args:`, 최대 512B)를 기록하고, **최신 10개만 보존**해 panic 루프가 사용자 프로필을 채우지 못하게 했습니다.
- 내부: 장경로(542자) 실사용 하네스 상시 편입, 릴리스 게이트 739,000 B.
- 계약: CLI/NDJSON v1 **추가·수정(버그)** 만 포함, 제거·의미 변경 없음.

## v1.1.1 (2026-12-05)

- **치명 오류(panic) 계약 정합**: 처리되지 않은 panic이 이제 **종료 코드 3**(치명 오류)으로 종료되고 `%LOCALAPPDATA%\Gurupia\AuraCopy\crash-<unix>-<pid>.txt`(버전·UTC·PID·위치·메시지)를 남깁니다. 이전에는 Windows 예외 코드(`0xC0000409`)로 끝나 계약 v1과 달랐고 진단 파일이 없었습니다.
- 계약 v1 §3 **보장 추가**(플래그·이벤트·종료 코드 의미 변경 없음). 1.1.0과 상호 호환.
- 내부: 릴리스 크기 게이트 739,000 B로 재산정(감축 2회 기록 — 성능 기준선 §5).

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
