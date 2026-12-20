# DECK WARS

핑크/시안 네온 홀로그램 턴테이블 DJ 배틀 게임. 폰의 음악 파일을 불러와 스크래치, SYNC, 키 변경을 할 수 있어요.

## APK 받는 방법 (GitHub에서 자동 빌드)

1. GitHub에서 새 저장소를 만들고 이 폴더의 파일을 모두 올려요. `.github` 폴더도 꼭 포함해야 해요.
2. 저장소의 Actions 탭에서 Build APK가 자동으로 실행돼요. 안 되면 Build APK를 골라 Run workflow를 눌러요.
3. 약 5~10분 뒤 실행 결과 화면 맨 아래 Artifacts의 deck-wars-apk를 내려받아요.
4. 압축을 풀면 app-debug.apk가 나와요. 폰에 옮겨 설치해요. 알 수 없는 앱 설치를 허용해야 할 수 있어요.

## 구조

- www/index.html : 게임 본체
- www/Tone.js : 키 변경용 오디오 라이브러리
- capacitor.config.json : 앱 이름과 ID
- .github/workflows/build-apk.yml : APK 자동 빌드 설정
