# AuraZip 변경 이력 (Public Release Notes)

## [1.22.3] - 2026-12-31
- **`7-Zip 26.07` 공식 엔진 업그레이드**: `7z.dll`·`7z.sfx`·`7z.exe`·Linux `7zz`를 공식 `26.07` 원본으로 교체하고 7z/LZMA 멀티스레드 레이스 컨디션 수정, ISO/CRAMFS/CPIO 지원 개선 및 보안·버그 수정을 반영했습니다.

## [1.22.2] - 2026-12-28

### 🔒 보안 · OOM 안정성 패치
- **PE 인스펙터 / MOTW / 설정 바운드 읽기 / 단일 EGG·ALZ mmap**: Optional Header·버전 정보 경계 검증으로 EOF OOB 패닉 및 FFI 정렬 UB를 제거하고, MOTW ADS `64 KiB` 상한/`ZoneId=3` 폴백, TOML(`1 MiB`)·설정/볼트(`4 MiB`) 바운드 읽기, 단일 `.egg`/`.alz` mmap 통합을 적용했습니다(Invariant #102).
- **WIC HEIC 픽셀 폭탄 & 가상 드래그 상한 가드**: `MAX_WIC_PIXELS = 64M`으로 1 GiB 할당을 차단하고 `dnd_stream` 항목 상한(`65,536`) 및 포화 산술을 적용했습니다(Invariant #103).

## [1.22.1] - 2026-12-27

### 🔒 보안 · 안정성 · 모듈화 패치
- **`aura-auraz-engine` 비신뢰 아카이브 하드닝**: Zstd 256 MiB 해제 상한, Zip-Slip 차단, `RecoveryHeader::validate`, 오버플로/루프 가드, prod `.unwrap()`/`.expect()` 0건(Invariant #100).
- **공유 아카이브 3크레이트 0 prod unwrap · ASAR · PE 상한**: ASAR 재귀 깊이(128)·증분 상한·`resolve_under` 추출 경로 가드 및 PE `VersionInfo` 4 MiB 상한(Invariant #101).
- **UI/백엔드 모듈 경량화**: `commands/diff_patch.rs` 분리 및 `ui/main.js` `182.4 → 149.0 KB` 정리.

## [1.22.0] - 2026-12-21

### ✨ AuraSuite 공용 다중 선반 연동
- `az_shelf_*` 비동기 IPC 8종과 `shelf-dialog.js`를 추가해 AuraSuite 공용 다중 선반을 생성·전환·삭제할 수 있습니다.
- `createDialog`·`batchExtractDialog`에서 `선반에서 불러오기`와 `전체 압축`/`각각 압축`/`일괄 풀기`/`현재 아카이브 담기`를 지원합니다. 공용 선반 UI는 이벤트 위임과 `escapeHtml`을 사용하며 인라인 `onclick`을 쓰지 않습니다.
- 보안·성능 정적 계약이 **98 불변식**으로 확장되었습니다.

### ⚡ UI 예산 헤드룸 회복
- `main.js` **198.6 → 182.4 KB**, `locales.js` **318.8 → 288.3 KB**로 정리해 데드 키를 제거하고 UI 모듈 예산 여유를 회복했습니다.

## [1.21.9] - 2026-12-19

### 실험적 기능: Explorer 오른쪽 드래그 앤 드롭 메뉴 (기본 꺼짐)
- 설정에서 `드래그 앤 드롭 메뉴 (실험적)`을 켜면 Explorer에서 우클릭 드래그로 대상 폴더에 압축 해제·압축을 실행할 수 있습니다. 기본 아이콘 있는 `AuraZip ▸` 하위 메뉴이며 계단식 설정을 끄면 평면 항목으로 표시됩니다.
- 지원 아카이브 1개는 `여기에 압축 풀기`·`새 폴더에 압축 풀기`, 2개 이상은 `각각의 폴더에 압축 풀기`를 제공합니다. 파일·폴더는 `여기에 ZIP으로 압축`·`여기에 7z으로 압축`·`여기에 AuraZ로 압축`, 여러 항목은 `각각 ZIP으로 압축`을 제공합니다. `압축 옵션...`은 대상 출력 폴더를 채워 기존 새 압축 대화상자를 엽니다.
- 엔진이 읽는 69개 아카이브 확장자를 드래그 추출 대상으로 인식합니다. SFX `.exe` 자동 인식은 제외합니다.

### 안전·안정성
- 자기 포함 압축 차단·고유 출력 이름·자동 덮어쓰기 금지·자동 승격 없음. 셸은 고정 인자만 전달하고 Rust가 대상·원본·형식을 재검증합니다.
- 다중 추출 중 암호 입력 취소 시 이전 아카이브를 재사용하지 않습니다. 여러 창의 동시 드래그 작업은 직렬화합니다.
- `압축 옵션...`의 대상 폴더와 충돌 안전한 기본 파일명을 유지하며 기존 파일을 덮어쓰지 않습니다.
- Windows 11 실제 Explorer에서 사용자가 핵심 동작 1~5를 확인했습니다. Windows 10·매우 큰 명령줄·대규모 네트워크 경로 등은 알려진 제한으로 문서화했습니다.

## [1.21.8] - 2026-12-18

### 수정: 암호화 알고리즘(`--crypto`/`crypto_algo`)의 포맷·값 검증 (Phase 686)
- `azc create`·직접 서비스 API에서 `crypto_algo`를 **AuraZ는 `aes256gcm`/`chacha20`만**, **`zip`은 `ZipCrypto`/`AES256`만** 허용하고, `zipx`·zstd ZIP·`7z`·`tar` 계열 등에서 알고리즘을 지정하면 `invalid_request`로 거부합니다. 이전에는 지원하지 않는 조합의 알고리즘 값이 성공 응답과 함께 무시될 수 있었습니다.
- `azc --crypto`는 AuraZ 전용임을 도움말에 명확히 했습니다. AuraZip UI는 이미 `zip`/`auraz`의 유효한 값만 전송하므로 정상 생성 동작·기존 암호화 결과는 변경하지 않았습니다.

### 수정: 암호화하지 못하는 포맷의 암호·허위 알고리즘 선택을 차단 (Phase 685)
- `tar`·`tgz`·`gz`·`xz`·`tar.zst`처럼 데이터 암호를 지원하지 않는 포맷에 암호를 설정하면 성공으로 보이지만 실제로는 암호화되지 않던 문제를 수정했습니다. 이제 해당 조합은 상태를 경고로 표시하고 제출을 차단하며, 서비스 계층도 지원하지 않는 포맷의 password·`encrypt_names`를 `invalid_request`로 거부합니다.
- `zipx`·`azip`·`zstd.zip`·`zipzs`의 순수 Rust ZIP 작성기는 ZipCrypto만 실제 적용하므로 AES-256 알고리즘 선택 UI를 제거했습니다. `ZipCrypto/AES-256` 선택을 실제로 적용하는 `zip`에서만 알고리즘 행을 표시합니다. 정상 ZipCrypto 암호는 계속 지원합니다.
- `tar.zst` 등 헤더 암호화 미지원 포맷에 남아 있던 `encryptNames` 상태는 전송하지 않으며, 서비스는 미지원 포맷의 `encrypt_names`도 명시적 오류로 처리합니다. 지원 포맷의 기존 정상 암호화 동작은 변경하지 않았습니다.

### 수정: 암호 없이 `파일명 암호화`를 켜면 무음으로 평문 파일명이 생성되던 문제 (Phase 684)
- 생성 다이얼로그(각각 압축 포함)와 일괄 변환에서 `파일명 암호화`를 체크한 채 암호를 비워 두면 앱은 성공을 표시했지만 엔진은 `encrypt_names`를 조용히 무시해 파일명·메타데이터가 평문으로 남았습니다. 이제 제출 전에 차단하고 "암호를 설정하거나 파일명 암호화를 해제하세요"라는 4개 언어 안내와 함께 암호 입력으로 포커스를 이동하며, 다이얼로그와 큐는 유지합니다.
- `aura-archive-service`의 `create`·`convert_archive_with_options`·`batch_convert`·`batch_compress_each`도 헤더 암호화 지원 포맷(`7z`/`exe`/`AuraZ`)에서 비어 있지 않은 암호가 없으면 `invalid_request`로 즉시 거부합니다(산출물·임시 폴더 생성 전). 직접 API/`azc` 호출자까지 보호하는 서버 측 방어선입니다.
- 비어 있지 않은 암호와 함께 정상 사용하는 기존 `파일명 암호화` 암호화·알고리즘·헤더 포맷은 변경하지 않았습니다.

### 수정: 모듈 분할 후 `main.js` 초기화 중단 회귀 (Phase 676)
- Phase 661·665의 UI 모듈 분할에서 `updateMarquee`·`loadLayout`·`closeQuickLook`·생성 다이얼로그 핸들러(`markPresetAsManual`·`openPasswordSetup`·`applyPasswordVisibility`·`applyPasswordSetup`·`clearPasswordSetup`)·`applyGeneralSettingsToUI`의 최상위 호출·이벤트 등록부가 `main.js`에 남아, 새로 빌드한 `main`에서 `ReferenceError`가 발생하고 그 뒤의 이벤트 바인딩(포맷 변경·고급 설정 토글·암호 설정 모달·퀵룩 닫기·단축키 등)이 중단되던 문제를 수정했습니다. 이벤트 핸들러는 정의 모듈(`archive-rows-selection.js`·`quicklook.js`·`create-dialog-presets.js`)로, 여러 뒤 로드 모듈에 의존하는 부트 초기화(`loadLayout`·`applyViewMode`·`applyGeneralSettingsToUI`)는 `index.html` 마지막 스크립트 `ui-bootstrap.js`로 옮겼습니다. (1.21.7 발행 태그에는 해당 함수·호출이 `main.js` 안에 있어 영향 없음 — 미발행 `main` 한정 회귀)

## [1.21.7]
- **개선: 프론트엔드 모듈화 및 기동 예산 강화** — UI 핵심 스크립트를 24개 독립 모듈로 분리해 초기 로드 크기를 대폭 경량화하고(`-35.2%`), 보안·성능 및 GUI 계약 검증을 강화했습니다.

## [1.21.6]
- **추가: SFX 페이로드 선택(원본 유지 / 7z 재압축)** — 변환 대화상자에서 `.auraz`·`.zip`·`.zst`·`.7z`를 재압축 없이 스텁과 결합해 AuraZ 자가 치유를 보존하거나, 최대 압축을 위해 7z 재압축을 선택할 수 있습니다.
- 암호가 있는 입력은 모던 스텁이 복호화하지 못하므로 7z 재압축으로 자동 전환되며 토스트로 안내합니다.

## [1.21.5]
- **수정: AuraZ(`.auraz`) SFX 해제 실패** — AuraZ SFX 트레일러 수정이 반영된 최신 스텁 4종을 내장해 `.auraz` SFX 실행 시 정상 해제 및 자가 치유를 지원합니다.

## [1.21.4]
- **수정(중요):** 256 MiB를 넘는 AuraZ(`.auraz`) 아카이브를 읽지 못하던 문제를 고쳤습니다. 생성은 성공으로 보였지만 검증·해제가 실패했습니다.
- 검증: 256 / 320 / 512 / 1024 MiB 아카이브 생성·검증 통과, 320 MiB 해제 후 SHA-256 일치.
- 압축 청크의 256 MiB 상한은 유지되어 손상 아카이브의 거대 크기 주장 보호는 그대로입니다.

## [1.21.3]
- zstd 래퍼 0.13.6 반영(C 라이브러리는 이미 1.6.0), `libzstd.dll` FFI 미채택 결정 문서화
## [1.21.2]
- 검증 토스트 14곳을 warn 레벨로 확대(누적 16곳) — error 지표는 실제 장애만
## [1.21.1]
- 로그 레벨 정책: 사용자 입력 검증 실패는 warn, 실제 장애만 error
- `extract.done` 이벤트로 압축 해제 결과(status/partial/missing/failed/elapsed) 기록
## [1.21.0]
- 오류 문구 10종을 "원인 → 다음 행동" 2문장으로 재작성(4개국어) — 다른 폴더 선택·나눠서 풀기·부분 복구·7-Zip·볼륨 수집 안내
- 7z 솔리드 아카이브 중간 손상에서 복구 엔트리는 원본과 바이트 동일함을 게이트로 고정(무음 손상 0)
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
