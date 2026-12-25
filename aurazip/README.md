# AuraZip

**Windows용 초고속 Rust · Zstd · AuraZ 자가치유 차세대 압축 유틸리티**

[![Latest Release](https://img.shields.io/badge/release-v1.22.0-0284c7.svg)](https://github.com/gurupia/AuraSuite/releases/tag/aurazip-v1.22.0)
[![Web Manual](https://img.shields.io/badge/docs-web%20manual-0ea5e9.svg)](https://gurupia.github.io/AuraSuite/aurazip/manual/)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-1e293b.svg)](#다운로드)

AuraZip은 대용량 아카이브를 빠르게 탐색·압축·복구하면서도, **별도 프로그램 없이 압축 내부의 이미지(`.avif`/`.heic`/EXIF 자동·수동 회전)·PDF·미디어·실행 파일(PE)을 즉시 미리보기**할 수 있는 경량 데스크톱 압축 유틸리티입니다.

---

## 주요 특징

- **초고속 압축 엔진**: `Fast ZIP(Zstd)`, `7z(LZMA2)`, `TAR.*` 10종 포맷과 **AuraZ(`.auraz`) Reed-Solomon 자가치유 복구 레코드** 내장
- **손상 아카이브 부분 복구**: 깨진 ZIP/7z/AuraZ에서도 정상 파일만 격리 복구하고 실패 목록 리포트 제공
- **내장 미리보기 & 3대 뷰어**: 우측 패널 · 퀵룩(`Space`) · 분리된 대화면 뷰어(`AuraZip 뷰어`)에서 `.png`/`.jpg`/`.webp`/`.avif`/`.heic` 썸네일과 EXIF 정보 토글(`I`), 90° 회전(`R`/`Shift+R`) 지원
- **생산성 도구**: F9 듀얼 분할 비교(폴더/아카이브 Diff 패치 내보내기 & 원클릭 적용), 중첩 아카이브 원클릭 드릴다운, 아카이브 내부 텍스트/정규식 검색(`Ctrl+Alt+F`), Windows Defender 연동 검사
- **Windows 탐색기 통합**: 우클릭 컨텍스트 메뉴, 다중 파일 각각 개별 압축(`batch compress each`), `azc` 헤드리스 CLI
- **AuraSuite 공용 다중 선반 연동(1.22.0)**: `선반에서 불러오기`·`전체 압축`/`각각 압축`/`일괄 풀기`/`현재 아카이브 담기` 지원 및 UI 예산 헤드룸 회복
- **Explorer 오른쪽 드래그 앤 드롭(1.21.9 실험적·기본 꺼짐)**: 설정에서 켜면 대상 폴더로 ZIP/7z/AuraZ 압축, 여기에/새 폴더에/각각 폴더에 압축 풀기, 각각 ZIP, 압축 옵션을 제공합니다.

---

## 다운로드

- **[최신 릴리스 바로가기 (v1.22.0)](https://github.com/gurupia/AuraSuite/releases/tag/aurazip-v1.22.0)**
  - `AuraZip-1.22.0-Setup.exe` — Windows 설치형 (탐색기 셸 확장·파일 연결 포함)
  - `AuraZip-1.22.0-Portable.zip` — 무설치 포터블 (`AuraZip.exe`, `azc.exe`)
  - `SHA256SUMS.txt` — 무결성 검증용 해시 목록

### SHA-256 무결성 검증 (PowerShell)
```powershell
Get-FileHash .\AuraZip-1.22.0-Setup.exe -Algorithm SHA256
Get-FileHash .\AuraZip-1.22.0-Portable.zip -Algorithm SHA256
```
출력된 해시값이 릴리스에 첨부된 `SHA256SUMS.txt`와 일치하는지 확인하세요. (자체 서명 인증서 안내 및 SmartScreen 관련 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.)

---

## 문서 & 지원

- **[사용자 매뉴얼](USER_MANUAL.md)** — 설치, 단축키, 자가치유(.auraz), 분할 비교/패치, CLI 사용법
- **[변경 이력](CHANGELOG.md)** — 버전별 주요 기능 및 개선 사항
- **[보안 · 서명 안내](SECURITY.md)** — 해시 검증 및 취약점 제보
- **[오픈소스 고지](https://github.com/gurupia/AuraSuite/blob/main/aurazip/THIRD-PARTY-NOTICES.md)** — 서드파티 라이선스 고지
- **[웹 매뉴얼](https://gurupia.github.io/AuraSuite/aurazip/manual/)** — 브라우저에서 바로 보는 사용 설명서
- **[버그 제보 · 기능 제안](https://github.com/gurupia/AuraSuite/issues)** — 제목에 `[AuraZip]`을 표기해 주세요
