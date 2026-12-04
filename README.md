# Matrix 소프트폰 배포

사내용 Windows SIP 소프트폰 **Matrix 소프트폰**의 설치 파일을 배포하는 저장소입니다.
소스 코드는 이 저장소에 없습니다.

## 설치

1. [최신 릴리스](https://github.com/Hancheol-Jeong/matrix-softphone-releases/releases/latest)에서 `MatrixSoftphone-Setup-<버전>.exe`를 내려받습니다.
2. 내려받은 파일을 실행합니다. 관리자 권한은 필요 없습니다(사용자별로 설치).
   - 서명되지 않은 프로그램이라 Windows SmartScreen이 "Windows의 PC 보호" 창을 띄울 수 있습니다.
     **추가 정보 → 실행**을 누르면 설치가 진행됩니다.
3. 앱을 실행하고 설정에서 SIP 서버와 계정 정보를 입력합니다.

- 지원: Windows 10 / 11 (64비트)
- 설치 위치: `%LOCALAPPDATA%\Programs\Matrix Softphone`
- 설정·통화 기록·연락처는 `%APPDATA%\MatrixSoftphone`에 있으며, 앱을 제거해도 남습니다.

## 자동 업데이트

설치한 뒤에는 앱이 새 버전을 스스로 찾습니다.
시작하고 15초 뒤와 6시간마다 확인하고, 새 버전이 있으면 창 위에 알림을 띄웁니다.
**지금 업데이트**를 누르면 내려받은 파일의 SHA-256을 확인한 뒤 설치하고 앱을 다시 실행합니다.
통화 중에는 업데이트하지 않습니다.

각 릴리스에는 다음 두 파일이 들어 있습니다.

| 파일 | 용도 |
| --- | --- |
| `MatrixSoftphone-Setup-<버전>.exe` | 설치 파일 |
| `latest.json` | 앱이 읽는 버전 정보 (버전, 설치 파일 이름, SHA-256, 변경 내용) |
