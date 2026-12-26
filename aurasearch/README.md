# ⚡ Gurupia AuraSearch (v3.10.5)

> **초고속 상주 시스템 파일 검색기 & 윈도우 생산성 올인원 플랫폼**  
> *(Everything 동급 10ms MFT/USN 검색 + Raycast급 퀵 런처 + 7대 글로벌 AI & DPAPI 키 볼트 + 2열 QuickDiff + TLS 모바일 Web Companion)*

[![Release](https://img.shields.io/badge/Release-v3.10.5-0ea5e9?logo=windows)](https://github.com/gurupia/AuraSuite/releases/tag/aurasearch-v3.10.5)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?logo=windows)]()
[![License](https://img.shields.io/badge/License-MIT-green)](#)

- **다운로드**: [AuraSearch v3.10.5 (Setup / Portable / SHA256SUMS.txt)](https://github.com/gurupia/AuraSuite/releases/tag/aurasearch-v3.10.5)
- **웹 소개 & 매뉴얼**: [제품 소개 페이지](https://gurupia.github.io/AuraSuite/aurasearch/) · [웹 매뉴얼](https://gurupia.github.io/AuraSuite/aurasearch/manual/)
- **사용자 매뉴얼 (Markdown)**: [USER_MANUAL.md](USER_MANUAL.md) · **변경 이력**: [CHANGELOG.md](CHANGELOG.md)

> **최신 변경(v3.10.5)**: CAD/DWF 미리보기 파서(`cad_preview.rs`) 실결함 4건·16 MiB 썸네일 폭탄 차단, `aura-search-engine` 0 prod `.unwrap()`/`.expect()`, PE `VersionInfo` 4 MiB 가드 및 공유 아카이브 크레이트(`asar.rs`·`aura-archive-service`·`aura-auraz-engine`) 보안 하드닝을 적용했습니다. 전체 이력은 [CHANGELOG.md](CHANGELOG.md).

---

## 🌟 핵심 기능

1. **10ms MFT/USN 초고속 검색 & 한글 초성/오타 매칭**: NTFS MFT 직접 파싱과 USN 저널 실시간 동기화로 파일 생성·이동·삭제를 즉시 반영하며, 비-NTFS(FAT32/exFAT/외장 드라이브) 온디맨드 색인도 지원합니다.
2. **반응형 미디어 갤러리 & 0ms QuickLook**: `object-fit: contain` 기반 종횡비 100% 보존, 2~8열 플루이드 그리드, `Space` 즉시 미리보기, WinRT OCR 텍스트 추출을 제공합니다.
3. **Gurupia AI & 독립 DPAPI 키 볼트**: OpenRouter, DeepSeek R1/V3, Cerebras, SiliconFlow, Qwen, Kimi, 로컬 LLM(Ollama/LMStudio/vLLM) 7대 프리셋과 Windows DPAPI 암호화 키 볼트를 지원합니다.
4. **2열 파일 비교기(QuickDiff) & QuickEditor**: 외부 툴 없이 앱 내부에서 텍스트/설정 파일을 즉시 비교·병합(`Ctrl+Shift+D`) 및 편집합니다.
5. **통합 퀵 런처(`Alt+A`) & 시스템 대시보드**: 설치 앱·열린 창·빠른 도구·원격 도구를 통합 실행하고, 포트 인스펙터·Hosts·시작프로그램·K-보안 클리너·파워 트윅을 관리합니다.
6. **HTTPS/TLS 모바일 Web Companion**: 자체 서명 TLS + PIN 5회 잠금 방어 + 단기 티켓 기반 QR 공유와 멀티탭 스냅샷을 제공합니다.
7. **100% 포터블 지원 (`.\UserData\`)**: 포터블 실행 시 설정·인덱스·북마크·키 볼트를 실행 폴더 내 `.\UserData\`에 독립 보관합니다.
