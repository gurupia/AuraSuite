# 보안 및 무결성 검증 안내 (AuraSuite Security Policy)

## 1. 다운로드 파일 무결성 검증
모든 제품 릴리스(`aurasearch-v*`, `aurazip-v*`, `aurapowertools-v*`)에는 `SHA256SUMS.txt`가 함께 제공됩니다.

```powershell
Get-FileHash .\<다운로드_파일명> -Algorithm SHA256
```

## 2. 자체 서명 인증서 및 Windows SmartScreen 안내
- `AuraZip` 로컬 RC/배포 바이너리는 자체 서명 인증서(`CN=Gurupia AuraZip (Self-Signed)`, Thumbprint: `1CE7B3E3A9AABA9EDFF4CC8FAE3D7374151B15B6`)로 서명되어 있습니다.
- Windows 환경에 따라 최초 실행 시 SmartScreen 경고가 표시될 수 있으며, `SHA256SUMS.txt` 해시 대조 후 실행하시기 바랍니다.

## 3. 보안 취약점 제보
- 파서 오류, 권한 상승, 경로 순회 등 보안 취약점을 발견하신 경우 이슈 제목에 `[Security]`를 표기해 비공개 연락 경로를 요청해 주세요.
