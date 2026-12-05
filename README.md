# Matrix 소프트폰 배포

사내용 SIP 소프트폰 **Matrix 소프트폰**의 설치 파일(Windows · macOS)과 음성 우선 처리 도구 **Matrix QoS 도우미**(Windows)를 배포하는 저장소입니다.
소스 코드는 이 저장소에 없습니다.

## 설치 (Windows)

1. [최신 릴리스](https://github.com/Hancheol-Jeong/matrix-softphone-releases/releases/latest)에서 `MatrixSoftphone-Setup-<버전>.exe`를 내려받습니다.
2. 내려받은 파일을 실행합니다. 관리자 권한은 필요 없습니다(사용자별로 설치).
   - 서명되지 않은 프로그램이라 Windows SmartScreen이 "Windows의 PC 보호" 창을 띄울 수 있습니다.
     **추가 정보 → 실행**을 누르면 설치가 진행됩니다.
3. 앱을 실행하고 설정에서 SIP 서버와 계정 정보를 입력합니다.

- 지원: Windows 10 / 11 (64비트)
- 설치 위치: `%LOCALAPPDATA%\Programs\Matrix Softphone`
- 설정·통화 기록·연락처는 `%APPDATA%\MatrixSoftphone`에 있으며, 앱을 제거해도 남습니다.

## 설치 (macOS)

1. [최신 릴리스](https://github.com/Hancheol-Jeong/matrix-softphone-releases/releases/latest)에서 `MatrixSoftphone-mac-<버전>.dmg`를 내려받아 엽니다.
2. **Matrix 소프트폰**을 응용 프로그램 폴더로 끌어다 놓습니다.
   - 자동 업데이트를 받으려면 응용 프로그램 폴더에 두고 실행해야 합니다.
3. 처음 열 때 "확인되지 않은 개발자" 경고가 뜨면 Finder에서 앱을 **우클릭 → 열기**를 누릅니다.
4. 마이크 권한을 허용하고, 설정에서 SIP 서버와 계정 정보를 입력합니다.

- 지원: macOS 13 이상, Apple Silicon · Intel
- 설정·통화 기록·연락처는 `~/Library/Application Support/MatrixSoftphone`, 비밀번호는 키체인에 있습니다.

## 자동 업데이트

설치한 뒤에는 앱이 새 버전을 스스로 찾습니다.
시작하고 15초 뒤와 6시간마다 확인하고, 새 버전이 있으면 창 위에 알림을 띄웁니다.
**지금 업데이트**를 누르면 내려받은 파일의 SHA-256을 확인한 뒤 설치하고 앱을 다시 실행합니다.
통화 중에는 업데이트하지 않습니다.

소프트폰 릴리스에는 다음 파일이 들어 있습니다.

| 파일 | 용도 |
| --- | --- |
| `MatrixSoftphone-Setup-<버전>.exe` | Windows 설치 파일 |
| `latest.json` | Windows 앱이 읽는 버전 정보 (버전, 설치 파일 이름, SHA-256, 변경 내용) |
| `MatrixSoftphone-mac-<버전>.dmg` | macOS 설치용 디스크 이미지 |
| `MatrixSoftphone-mac-<버전>.zip` | macOS 자동 업데이트용 앱 묶음 |
| `latest-mac.json` | macOS 앱이 읽는 버전 정보 (zip 이름, SHA-256, 변경 내용) |

## Matrix QoS 도우미 (Windows)

MatrixCloud · MatrixTalk · 웹 전화(브라우저)가 보내는 음성 패킷에 우선 처리 표시(DSCP)를 붙이는 Windows 정책을 관리하는 별도 프로그램입니다.
사내망 · 와이파이 장비가 이 표시를 따르면 회선이 붐빌 때도 음성이 먼저 지나갑니다. 인터넷 구간에서는 표시가 지워질 수 있어 효과는 사내망 · 와이파이 구간에 한정됩니다.

**내려받기**: [릴리스 목록](https://github.com/Hancheol-Jeong/matrix-softphone-releases/releases)에서 제목이 **Matrix QoS 도우미**인 릴리스 (현재 [0.4.1](https://github.com/Hancheol-Jeong/matrix-softphone-releases/releases/tag/qos-v0.4.1), 태그 `qos-v<버전>`).
"Latest" 표시는 소프트폰 릴리스에만 붙으므로, QoS 도우미는 "최신 릴리스" 링크로 받을 수 없습니다.

| 파일 | 용도 |
| --- | --- |
| `MatrixQoS-<버전>.exe` | 실행 파일 하나 (설치 없음, .NET 설치 불필요) |
| `MatrixQoS-<버전>.exe.sha256` | 파일 확인용 SHA-256 |

1. `MatrixQoS-<버전>.exe`를 내려받아 실행합니다. SmartScreen 창이 뜨면 **추가 정보 → 실행**을 누릅니다.
2. **규칙** 화면에서 필요한 규칙(MatrixCloud 음성 · SIP, MatrixTalk 음성 · SIP, 웹 전화 음성)을 켭니다. 바로 적용되지 않고 초안에 담깁니다.
3. **변경 내용 보고 적용 → 관리자 확인하고 적용**을 누르고 Windows 관리자 확인 창에서 **예**를 누릅니다.
4. 통화를 하나 걸어 둔 채 **적용 확인**을 누르면 15초 동안 패킷을 잡아 표시가 실제로 붙었는지 보여 줍니다.

- 지원: Windows 10 2004 이상 / 11 (64비트). 보기만 할 때는 일반 권한, 정책을 바꾸거나 패킷을 잡을 때만 관리자 확인이 필요합니다.
- 이 도구는 이름이 `MatrixQoS · `로 시작하는 정책만 만들고 지웁니다. Matrix 소프트폰이 넣은 정책, 그룹 정책, 다른 프로그램의 정책은 건드리지 않습니다.
- 도메인에 가입하지 않은 PC는 처음 적용할 때 Windows 설정 하나(`Do not use NLA`)를 함께 켭니다. 이때는 **PC를 다시 시작**해야 표시가 붙습니다.
- 정책을 넣기 전부터 실행 중이던 프로그램은 다시 시작해야 새 연결부터 표시가 붙습니다.
- 규칙은 `%ProgramData%\MatrixQoS\rules.json`에 저장됩니다 (PC의 모든 사용자 공통).

### 여러 PC에 같은 규칙 넣기

기준 PC에서 **가져오기 · 내보내기 → 파일로 내보내기**로 규칙 파일을 만든 뒤, 대상 PC에서 화면으로 가져오거나 명령줄로 바로 적용합니다.

```powershell
MatrixQoS.exe --import 규칙.json --apply --quiet
```

| 명령 | 하는 일 |
| --- | --- |
| `--import 파일 --apply` | 파일의 규칙으로 바꾸고 바로 적용 (`--merge`를 더하면 파일에 없는 규칙은 남겨 둠) |
| `--apply` | 저장된 규칙을 다시 적용 (정책이 지워졌을 때 복구) |
| `--remove-all` | 이 도구가 만든 정책을 모두 지우고 규칙을 모두 끔 |
| `--status [--out 파일]` | 지금 상태를 글로 출력 |
| `--quiet` | 결과 창을 띄우지 않음 |

종료 코드: **0** 성공 · **3** 성공했지만 PC 다시 시작 필요 · **2** 실패 · **5** 관리자 확인 취소 · **1** 잘못된 옵션.
관리자 권한(또는 SYSTEM)으로 실행하면 확인 창 없이 바로 적용되므로, 배포 도구나 시작 스크립트에서는 그렇게 실행합니다.
