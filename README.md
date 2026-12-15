# 영어 한 모금

하루 5분, 입문 생활영어 듣기와 오답 복습을 위한 한국어 웹앱입니다. 서버·로그인·API 키·설치 없이 동작합니다.

- 일상, 여행, 카페·식당 표현 30개 중 매일 5문장
- 영어 음성, 느린 재생, 영어 문장 보기
- 한국어 뜻 고르기와 핵심 표현 해설, 오답만 다시 풀기
- 진행 상황은 사용 중인 브라우저에만 저장됩니다. 기기 간 동기화는 없습니다.
- 학습 날짜는 기기의 현지 날짜를 기준으로 합니다. 화면을 오래 열어두었다면 새로고침하세요.
- 듣기는 미리 생성한 미국 영어 MP3 파일을 사용합니다. 음성을 사용할 수 없어도 문장 보기와 퀴즈는 가능합니다.

## 바로 사용하기

압축을 푼 뒤 index.html을 브라우저에서 엽니다. 브라우저가 로컬 파일의 기록 저장을 막으면 GitHub Pages 또는 로컬 서버에서 열어보세요.

로컬 서버(선택): 프로젝트 폴더에서 python3 -m http.server 8000 실행 후 http://localhost:8000 열기.

## GitHub Pages에 올리기

1. 별도의 GitHub 저장소를 만들고 index.html, README.md, audio 폴더를 저장소 최상단에 업로드합니다.
2. 저장소의 Settings → Pages에서 Deploy from a branch, main, / (root)를 선택합니다.
3. 배포가 끝나면 Pages가 표시하는 URL에서 앱을 엽니다. 공개 Pages로 배포할 경우 사이트를 다른 사람도 열 수 있습니다.

문제를 수정하거나 추가할 때는 index.html의 groups 목록과 해당 번호의 audio/v1 MP3를 함께 편집합니다. 현재 앱은 주제당 10개씩 구성된 3개 주제에 맞춰 출제합니다.

미국 영어 음성: [Piper LJSpeech](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/ljspeech/medium)로 합성했습니다.
