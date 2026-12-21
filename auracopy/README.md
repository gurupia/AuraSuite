# AuraCopy

Windows 10/11 x64용 **FastCopy 스타일 고속 복사·동기화** 도구입니다. GUI와 CLI를 하나의 포터블 EXE로 제공합니다.

- **다운로드**: [AuraCopy v1.10.0](https://github.com/gurupia/AuraSuite/releases/tag/auracopy-v1.10.0)
- **웹 매뉴얼**: <https://gurupia.github.io/AuraSuite/auracopy/manual/>
- **제품 소개**: <https://gurupia.github.io/AuraSuite/auracopy/>

## 특징

- 원자적 출력(`.tmp` 스테이징 후 교체)과 취소 시 잔여 파일 정리
- blake3 인라인·재읽기 검증(훼손 시 대상 삭제)
- NTFS ADS 기본 보존, DACL 선택 보존, Move 안전(메타데이터 실패 시 원본 유지)
- 무인 실행: `--job` 프로파일, `--summary` JSON, `--log-dir` 로그 회전, `--notify beep`
- NDJSON 이벤트(`started`/`item_done`/`error`/`completed`) + 종료 코드 0/1/2/3 (Stable v1)
- GUI: OLE 드래그 앤 드롭, 세션 복원, 중단 배치 재개, 1회 승격 안내

## 요구 사항

- Windows 10 / 11 x64
- 런타임 의존 없음(포터블 단일 EXE)
- NTFS 권장(ADS/DACL 보존)

## 지원

- 1.0.x는 **24개월 LTS**(보안·회귀 패치 중심)입니다.
- 문제 보고: <https://github.com/gurupia/AuraSuite/issues>

## 라이선스

- **AuraCopy**: MIT License — [LICENSE](../LICENSE) · [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md)
- `Cargo.toml`의 `MIT OR Apache-2.0`은 소스 라이선스 메타데이터이며, 공개 배포본은 MIT 옵션으로 제공됩니다.
