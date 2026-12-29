# 배포본 확인과 보안 제보

DarkLight 1.1.4의 배포 파일은 `DarkLight-1.1.4-Universal.zip`입니다. ZIP과 `SHA256SUMS.txt`를 같은 폴더에 받은 뒤 해당 폴더에서 다음 명령을 실행할 수 있습니다.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

`OK`는 ZIP이 체크섬과 일치한다는 의미입니다. 압축을 푼 폴더에서 서명과 공증도 확인할 수 있습니다.

```sh
codesign --verify --strict --all-architectures --verbose=2 DarkLight.app
spctl --assess --type execute --verbose=2 DarkLight.app
```

공식 1.1.4 배포본의 서명자는 **Developer ID Application: Eungil Lee (4ZWMCA2DHJ)**이며, Gatekeeper 검사 결과는 `accepted`, `source=Notarized Developer ID`입니다. 검증이 실패하면 실행을 중단하고 공식 릴리스에서 다시 받으세요.

## 보안 문제

저장소의 **Security → Report a vulnerability**가 보이면 비공개로 제보해 주세요. 해당 기능이 없으면 공개 이슈에는 비공개 연락 방법을 요청하는 글만 남겨 주세요. 취약점의 재현 절차, 비밀번호, 인증서 개인 키, 개인정보가 담긴 로그는 공개하지 마세요.

## English

Run the commands above in the download and extracted app directories respectively. Verify both the checksum and signing identity. If verification fails, do not run the app. Use private vulnerability reporting when available. Otherwise request a private channel without disclosing sensitive details.
