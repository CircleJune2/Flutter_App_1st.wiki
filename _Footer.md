모든 과정은 Flutter 공식 사이트인 https://flutter-ko.dev/ 를 참고하였습니다.

===========================================================

1. Flutter 환경 구성.

   -> https://flutter-ko.dev/docs/get-started/install/windows

오류1>
- C:\workspace\flutter_windows_1.22.6-stable\flutter\bin>flutter
Error: Unable to find git in your PATH.
->환경변수에 아래 2가지 추가
C:\Program Files\Git\bin\git.exe;C:\Program Files\Git\cmd;C:\Windows\System32

- git exe설치

- 상태확인 
flutter doctor -v

오류1>flutter plugin not installed this adds flutter specific functionality
Android Studio에 세팅-plugin에서 flutter 랑 dart설치

2. Flutter 프로젝트 생성

   -> https://flutter-ko.dev/docs/get-started/test-drive?tab=androidstudio
   -> 생성된 결과물은 첨부파일로 첨부

3. Flutter 프로젝트 열기

   -> https://flutter-ko.dev/docs/get-started/test-drive?tab=androidstudio
   -> 생성된 프로젝트에서 Android 폴더만 Android Studio로 열기