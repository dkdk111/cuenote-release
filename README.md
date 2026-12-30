<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
  <img src="images/logo-light.svg" alt="Cuenote" width="320">
</picture>

### 유튜브를 장면으로 읽는 노트

링크를 넣으면 구간, 핵심 문장, 정리를 만들고, 글 어디를 눌러도 그 장면부터 재생해요.<br>
내 컴퓨터에서 돌고, 분석은 내 **Claude** 또는 **ChatGPT(Codex)** 구독으로 해요. API 키는 필요 없어요.

[![최신 버전](https://img.shields.io/github/v/release/dkdk111/cuenote-release?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=E8501A)](https://github.com/dkdk111/cuenote-release/releases/latest)
![윈도우와 맥](https://img.shields.io/badge/%EC%9C%88%EB%8F%84%EC%9A%B0%20%C2%B7%20%EB%A7%A5-Python%203.10%2B-52525b)
![Claude와 Codex](https://img.shields.io/badge/AI-Claude%20%C2%B7%20Codex-52525b)

[![Cuenote 내려받기](https://img.shields.io/badge/Cuenote-%EB%82%B4%EB%A0%A4%EB%B0%9B%EA%B8%B0-E8501A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dkdk111/cuenote-release/releases/latest/download/Cuenote.zip)

</div>

![분석이 끝난 영상 화면](images/video.jpg)

## 무엇을 해 주나요

| 기능 | 하는 일 |
|---|---|
| **구간과 정리** | 영상을 주제별 구간으로 나누고 한 장짜리 정리를 만들어요 |
| **핵심 문장** | 중요한 문장에 형광펜을 치고 시간축에 표시해요 |
| **장면 이동** | 구간, 문장, 시각을 누르면 그 장면부터 재생해요 |
| **영상에게 묻기** | 궁금한 것을 물으면 근거 장면과 함께 답해요 |
| **메모와 보관함** | 내 생각을 남기고, HTML 문서와 md 노트로 저장해요 |
| **한국어 자막** | 외국 영상에 한국어 자막을 만들어 영상 위에 띄워요. 누를 때만 AI를 써요 |
| **Cuenote 유튜브 자막·정리** | 유튜브를 보면서 옆에서 정리를 보고 한국어 자막을 띄워요(크롬 계열 확장) |

## 영상에게 물어보기

![질문에 근거 장면과 함께 답하는 화면](images/ask.jpg)

## 유튜브 옆에 띄워 보기: Cuenote 유튜브 자막·정리

크롬 계열 브라우저의 확장 프로그램이에요. 유튜브를 보는 창 **오른쪽에 패널**이 열려서, 영상을 가리거나 다른 탭으로 옮기지 않고 함께 볼 수 있어요.

<img src="images/panel.jpg" alt="왼쪽은 한국어 자막이 뜬 유튜브 영상, 오른쪽은 Cuenote 패널">
<sub>유튜브 화면(왼쪽)과 패널(오른쪽)을 나란히 놓은 모습이에요.</sub>

- **구간·핵심·자막**: 재생 위치를 따라 지금 대목이 표시돼요. 시각을 누르면 유튜브 영상이 그 장면으로 가요.
- **질문·메모**: 보다가 바로 묻고, 지금 장면에 메모해요.
- **한국어 자막**: 외국 영상은 버튼 하나로 유튜브 영상 위에 한국어 자막을 띄워요.

**설치(한 번만)**

1. 주소창에 `chrome://extensions`를 열고 오른쪽 위 **개발자 모드**를 켜요.
2. **압축해제된 확장 프로그램을 로드**를 눌러 `Cuenote/03_개발/extension` 폴더를 골라요.
3. Cuenote를 켠 채 유튜브 영상에서 확장 아이콘을 눌러요.

Cuenote가 새 판이 되면 확장도 패널을 열 때 저절로 새 판이 돼요.

## 내 방식대로

<img src="images/settings.jpg" alt="설정 화면" width="70%">

설정에서 쓸 AI, 품질, 업데이트 방식을 골라요.

## 시작하기

1. [Cuenote.zip](https://github.com/dkdk111/cuenote-release/releases/latest/download/Cuenote.zip)을 받아 문서 폴더처럼 오래 둘 곳에 풀어요.
2. Claude Code나 Codex를 쓰고 있다면 `Cuenote` 폴더를 열고 **"설치해 줘"** 라고 하세요. 폴더의 안내를 읽고 필요한 것을 차례로 설치해요.
3. `시작.bat`(윈도우) 또는 `시작.command`(맥)를 더블클릭하고, 유튜브 링크를 붙여 넣어요.

AI 도구 없이 직접 설치하려면 zip 안의 `설치_안내.md`를 따라 하세요. 처음 쓰는 법은 앱 오른쪽 위 **도움말**에 있어요.

### 필요한 것

- 윈도우 또는 맥, Python 3.10 이상
- [Claude Code](https://code.claude.com/docs/en/setup)와 Claude Pro 이상 구독, **또는** Codex CLI와 ChatGPT 계정
- 선택: ffmpeg(장면 사진), Node.js, faster-whisper(자막 없는 영상)

## 업데이트

Cuenote를 켤 때 새 판이 있으면 자동으로 받아 깔아요. 보관함과 작업 자료는 그대로 남고, 바꾸기 전 파일은 `작업캐시/backup-버전`에 남아요. 설정에서 **알려만 주기**나 **끄기**로 바꿀 수 있어요.

## 내 자료는 어디로 가나요

- 저장한 노트, 메모, 작업 자료는 내 컴퓨터의 `Cuenote` 폴더에만 쌓여요. 서버는 내 컴퓨터(127.0.0.1)에서만 열려요.
- **분석과 질문을 할 때는 영상의 자막과 내 질문이 내 구독 계정을 거쳐 Anthropic 또는 OpenAI로 전달돼요.** 사용량도 내 구독에서 들어요.
- 화면을 그릴 때 유튜브 영상과 글꼴(jsDelivr)을 인터넷에서 불러와요.
- 자동 업데이트는 이 저장소의 릴리스에서 https로 받고, 함께 올린 sha256 값과 같을 때만 깔아요.

## 알아 두세요

- 개인 학습과 기록을 위한 도구예요. 영상의 저작권은 만든 사람에게 있으니 정리본을 다시 배포할 때는 원저작자를 확인하세요.
- 맥은 아직 실제 기기에서 확인하지 못했어요. 막히는 곳을 알려 주시면 고칠게요.
- 화면 속 예시는 "홍아린 AI"와 "OpenRig Tutorials" 채널의 영상을 분석한 것이에요. 영상 그림은 흐리게 처리했어요.

---

<div align="center">

### 만든 사람 DK

**디케이의 AI 공작소**는 AI로 이것저것 만들어 보는 작업장이에요.<br>
구경만 해도 되고, 초보 질문이 제일 반가운 곳이에요.

[오픈채팅방 들어가기](https://open.kakao.com/o/gVvW4YJi) · [DK 사이트](https://dk-profile.netlify.app)

</div>
