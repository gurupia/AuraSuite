# AuraZip 변경 이력 (Public Release Notes)

## [1.14.0] - 2026-11-28

### 주요 신규 기능 & 개선
- **`.avif` / `.heic` 이미지 지원 & 3대 뷰어 회전/EXIF 토글**:
  - `.avif` 네이티브 썸네일·미리보기 및 Windows WIC 기반 `.heic`/`.heif` 디코딩 지원
  - EXIF `Orientation`(1~8) 자동 회전 보정 및 해상도·카메라·노출·촬영일 배지 표시
  - 우측 미리보기 · 퀵룩 · 분리된 대화면 뷰어(`AuraZip 뷰어`) 공용 90° 좌/우 회전(`R` / `Shift+R`) 및 EXIF 정보 표시 옵션 토글(`ⓘ` / `I`)
- **아카이브 탐색 · 검색 · 보안**:
  - 큰 아이콘/아이콘 뷰 실시간 이미지 썸네일 미리보기
  - 아카이브 내부 텍스트/정규식 내용 검색(`Ctrl+Alt+F`)
  - 중첩 아카이브 원클릭 드릴다운 및 브레드크럼 복귀
  - Windows Defender 수동 검사 및 압축 풀기 전 자동 악성코드 검사 옵션
- **생산성 · 복구 · Diff 패치**:
  - 다중 파일/폴더 각각 개별 압축(`batch compress each`) & Windows 탐색기 컨텍스트 메뉴 연동
  - 일괄 포맷 변환 10종(`tar.zst`/`tar.gz`/`tar.xz`/`tar.bz2`/`tar.lz4` 포함) 및 손상 아카이브 부분 복구(`best-effort`)
  - F9 아카이브 비교 감사 리포트 내보내기(`.md`/`.json`/`.txt`) · Diff 패치 아카이브 내보내기 & 원클릭 병합 적용기
  - 디스크/파일시스템 이미지 10종(`vhd`, `vhdx`, `vdi`, `qcow`, `qcow2`, `apfs`, `hfs`, `ext2`, `ext3`, `ext4`) 탐색 지원
- **보안 & 안정성**:
  - RustCrypto 0.11(`aes-gcm`, `chacha20poly1305`) · `argon2 0.6` 암호 스택 업그레이드
  - 도구 메뉴 2열 메가 드롭다운 및 좁은 창 반응형 레이아웃 개선
