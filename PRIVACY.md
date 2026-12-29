# DarkLight 개인정보 처리 안내

적용 버전 **1.1.4**

DarkLight는 계정 가입을 요구하지 않으며 앱 자체에서 개인정보, 사용 통계, 광고 식별자 또는 충돌 보고서를 수집하거나 외부 서버로 전송하지 않습니다.

| 기능 | Mac에서 처리하는 정보 |
| --- | --- |
| 화면 모드 | 현재 시스템 모드와 자동 전환 설정을 읽습니다. 사용자가 더블 클릭하면 화면 모드를 바꾸고 기존 자동 설정을 유지하도록 시도합니다. |
| 자동화 | 기본 전환 함수를 사용할 수 없는 경우 System Events에 화면 모드 변경을 요청합니다. |
| 잠자기 방지 | 마지막 선택을 사용자 환경설정에 저장합니다. 앱이 실행 중일 때만 전원 관리 요청을 유지합니다. |
| 로그인 시 시작 | 사용자가 선택하면 macOS 로그인 항목에 등록하거나 등록을 해제합니다. |

GitHub에서의 다운로드와 공개 이슈 작성에는 GitHub의 정책이 적용됩니다. 문제를 제보할 때는 화면에 표시된 계정 이름, 알림 및 개인 파일 경로를 가려 주세요.

## English

DarkLight 1.1.4 requires no account and sends no personal data, analytics or crash reports to a developer server. It reads system appearance settings, remembers the keep-awake preference locally and uses macOS services for appearance, power management and login items. The System Events fallback may request Automation permission. GitHub separately handles downloads and issues.
