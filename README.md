# Gurupia AuraSuite

**Windows용 초경량 · 초고속 네이티브 유틸리티 스위트 (`AuraSearch` · `AuraZip` · `AuraPowerTools` · `AuraTools Suite 14종`)**

[![Portal](https://img.shields.io/badge/Portal-GitHub%20Pages-0284c7.svg)](https://gurupia.github.io/AuraSuite/)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-1e293b.svg)](#제품군-및-다운로드)

`Gurupia AuraSuite`는 무거운 런타임 의존성 없이 **Rust + Win32/Slint/Tauri 네이티브**로 설계된 Windows 생산성 유틸리티 제품군입니다.

---

## 제품군 및 다운로드

| 제품 | 최신 버전 | 핵심 기능 | 매뉴얼 · 변경이력 | 다운로드 태그 |
| :--- | :---: | :--- | :--- | :--- |
| **AuraSearch** | `v3.4.0` | NTFS MFT/USN `10ms` 실시간 파일 검색, 한글 초성, 웹 컴패니언, OCR/내용 검색 | [매뉴얼](aurasearch/USER_MANUAL.md) · [변경이력](aurasearch/CHANGELOG.md) | [`aurasearch-v3.4.0`](https://github.com/gurupia/AuraSuite/releases/tag/aurasearch-v3.4.0) |
| **AuraZip** | `v1.14.0` | Zstd/7z/AuraZ 자가치유 압축, 38종 포맷, `.avif`/`.heic`·EXIF 3대 뷰어, F9 Diff 패치 | [매뉴얼](https://github.com/gurupia/AuraSuite/blob/main/aurazip/USER_MANUAL.md) · [변경이력](https://github.com/gurupia/AuraSuite/blob/main/aurazip/CHANGELOG.md) | [`aurazip-v1.14.0`](https://github.com/gurupia/AuraSuite/releases/tag/aurazip-v1.14.0) |
| **AuraPowerTools & AuraTools Suite** | `v0.8.0` | Slint 네이티브 시스템 트윅·롤백, K-보안 점검 + **14종 독립 Win32 진단 도구** | [매뉴얼](aurapowertools/USER_MANUAL.md) · [변경이력](aurapowertools/CHANGELOG.md) | [`aurapowertools-v0.8.0`](https://github.com/gurupia/AuraSuite/releases/tag/aurapowertools-v0.8.0) |

---

## 무결성 검증 및 지원

- 모든 릴리스에는 `SHA256SUMS.txt`가 첨부됩니다. 실행 전 `Get-FileHash <파일명> -Algorithm SHA256`으로 해시를 확인하세요.
- **[보안 · 서명 안내 (SECURITY.md)](SECURITY.md)**
- **[버그 제보 · 기능 제안 (Issues)](https://github.com/gurupia/AuraSuite/issues)**
