# 🌟 Gurupia AuraSuite

> **Windows 10/11 x64용 초경량 · 초고속 네이티브 Rust 유틸리티 스위트**  
> **AuraSearch** (10ms 파일 검색) · **AuraZip** (자가치유 차세대 압축) · **AuraPowerTools** (시스템 최적화 & 15종 진단 도구)

🌐 **공식 소개 포털**: https://gurupia.github.io/AuraSuite/  
📖 **웹 매뉴얼**: [AuraSearch](https://gurupia.github.io/AuraSuite/aurasearch/manual/) · [AuraZip](https://gurupia.github.io/AuraSuite/aurazip/manual/) · [AuraPowerTools](https://gurupia.github.io/AuraSuite/aurapowertools/manual/)

---

## 📦 제품군 라인업 & 최신 릴리스

| 제품 | 최신 버전 | 핵심 특징 | 다운로드 · 문서 |
| :--- | :---: | :--- | :--- |
| **⚡ AuraSearch** | **v3.10.3** | NTFS MFT/USN 10ms 검색, 한글 초성/오타, **우측 슬라이드 `선반 (N)` 다중 선반 패널**, **`AuraCopy.exe` 동봉**, 7대 AI 프리셋 & DPAPI 키 볼트, QuickDiff/QuickEditor, WinRT OCR, TLS 웹 컴패니언, 썸네일 캐시 상한(300/600/1200), 100% 포터블(`.\UserData\`) | [릴리스](https://github.com/gurupia/AuraSuite/releases/tag/aurasearch-v3.10.3) · [웹 매뉴얼](https://gurupia.github.io/AuraSuite/aurasearch/manual/) · [사용자 매뉴얼](aurasearch/USER_MANUAL.md) · [변경이력](aurasearch/CHANGELOG.md) |
| **🗜️ AuraZip** | **v1.22.0** | 7z/ZIP/Zstd/AuraZ(RS-ECC 자가치유), **공용 다중 선반 연동**, Explorer 오른쪽 드래그 앤 드롭 메뉴(실험적·기본 꺼짐), Direct D&D 0MB 스트리밍 추출, `.avif`/`.heic`·EXIF 3대 뷰어(`R`/`Shift+R`/`I`), F9 Diff/패치, SFX 페이로드 선택 | [릴리스](https://github.com/gurupia/AuraSuite/releases/tag/aurazip-v1.22.0) · [웹 매뉴얼](https://gurupia.github.io/AuraSuite/aurazip/manual/) · [사용자 매뉴얼](aurazip/USER_MANUAL.md) · [변경이력](aurazip/CHANGELOG.md) |
| **🛠️ AuraPowerTools** | **v0.12.0** | Slint 네이티브 트레이 허브(~22MB RAM), 원자적 롤백 원장, Windows 보호 가드 + **15종 독립 Win32 진단 도구**(`AuraTools Suite`, `AuraHashView` 포함) | [릴리스](https://github.com/gurupia/AuraSuite/releases/tag/aurapowertools-v0.12.0) · [웹 매뉴얼](https://gurupia.github.io/AuraSuite/aurapowertools/manual/) · [사용자 매뉴얼](aurapowertools/USER_MANUAL.md) · [변경이력](aurapowertools/CHANGELOG.md) |

---

## 🔒 무결성 검증 & SmartScreen 안내

모든 공식 바이너리는 각 릴리스에 포함된 `SHA256SUMS.txt`로 무결성을 검증할 수 있습니다.

```powershell
Get-FileHash .\다운로드파일 -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

- 자체 서명(`Self-Signed`) 또는 미서명 빌드는 첫 실행 시 Windows SmartScreen 경고가 표시될 수 있으며, 해시 검증 후 `추가 정보 -> 실행`으로 실행할 수 있습니다.
- 보안 정책 및 취약점 제보: [SECURITY.md](SECURITY.md) · [AuraZip 제3자 라이선스 고지](aurazip/THIRD-PARTY-NOTICES.md)

## 🐞 버그 제보 & 기능 제안

- [버그 리포트 작성](.github/ISSUE_TEMPLATE/bug_report.md)
- [기능 제안 작성](.github/ISSUE_TEMPLATE/feature_request.md)

## ⚖️ 라이선스

- 프로젝트 기본 라이선스: **MIT** — [LICENSE](LICENSE)
- AuraSearch·AuraPowerTools는 MIT 라이선스입니다.
- AuraTools Suite의 15개 Native Tools는 소스에서 이중 라이선스(**MIT OR Apache-2.0**)이며, 본 배포에서는 MIT 옵션을 적용합니다.
- AuraZip·AuraCopy·AuraConvert는 소스에서 이중 라이선스(**MIT OR Apache-2.0**)이지만, 본 배포에서는 MIT를 적용합니다.
- 서드파티 구성요소 고지: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
