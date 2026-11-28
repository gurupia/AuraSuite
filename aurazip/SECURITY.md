# 보안 및 무결성 검증 안내 (Security Policy)

## 1. 다운로드 파일 무결성 검증
모든 공식 릴리스에는 `SHA256SUMS.txt`가 함께 제공됩니다. 설치 또는 실행 전 아래 명령으로 해시를 대조하세요.

```powershell
Get-FileHash .\AuraZip-1.14.0-Setup.exe -Algorithm SHA256
Get-FileHash .\AuraZip-1.14.0-Portable.zip -Algorithm SHA256
```

## 2. 코드 서명 및 Windows SmartScreen 안내
- 현재 AuraZip 릴리스 바이너리는 자체 서명 인증서(`CN=Gurupia AuraZip (Self-Signed)`, Thumbprint: `1CE7B3E3A9AABA9EDFF4CC8FAE3D7374151B15B6`)로 서명되어 있습니다.
- Windows 환경에 따라 최초 실행 시 SmartScreen 경고가 표시될 수 있으며, 이 경우 `SHA256SUMS.txt` 해시와 서명 지문(Thumbprint) 일치 여부를 확인한 후 실행하시기 바랍니다.

## 3. 보안 취약점 제보
- 보안 취약점이나 악성 파일 파싱 크래시(Zip-Slip, EXIF/아카이브 파서 오류 등)를 발견하신 경우, 공개 이슈에 재현 파일 전체를 올리기 전에 이슈 제목에 `[Security]`를 표기해 비공개 연락 경로를 요청해 주세요.
