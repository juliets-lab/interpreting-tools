# JULIET'S LAB · 통역 연습 및 보조 도구 (Interpreting Practice & Assistance Tools)

[![DOI](https://zenodo.org/badge/github/1475188029.svg)](https://doi.org/10.5281/zenodo.24651163)

홈페이지: https://juliets-lab.github.io
사용설명서: https://juliets-lab.github.io/interpreting-tools/manual.html

화면 오른쪽 위의 **한국어 | English** 버튼으로 모든 도구와 사용설명서를 영어로 볼 수 있습니다. (English interface available via the language switch at the top right.)

**설계·개발: 이주리애 (이화여자대학교 통역번역대학원)** · 바로 쓰기: https://juliets-lab.github.io/interpreting-tools/

통역 학습자가 혼자 연습하고 자동 피드백을 받을 수 있도록 만든 브라우저용 도구 모음입니다.
설치 없이 웹 주소로 열어 PC와 휴대폰에서 씁니다.

| 도구 | 파일 | 내용 |
|---|---|---|
| 순차통역 | `consecutive.html` | 음원을 원하는 곳에서 나누거나, 텍스트를 붙여 넣고 `//`로 나눠 브라우저가 읽어 주게(TTS) 한 뒤 구간별로 통역 |
| 동시통역 | `simultaneous.html` | 음원 파일 또는 텍스트를 브라우저가 읽어 주는(TTS) 동안 통역 녹음, 시작 지연·EVS 추정, 원음과 맞춰 듣기 |
| 문장구역 | `sight.html` | 자동 스크롤·점진 공개·준비 시간·제한 시간을 설정해 원문을 보며 통역 |
| 전문용어 연습 | `terms.html` | 원문에서 AI가 명사·동사·관용구 카드를 만들고, 양방향 플래시카드와 듣고 바로 말하기 연습 (휴대폰 가능) |
| 숫자 연습 | `numbers.html` | 단위·소수점·큰 수가 섞인 무작위 숫자를 듣고 바로 옮겨 말하기, 잠시 뒤 답 확인 (휴대폰 가능) |
| 쉐도잉 (준비 중) | `shadowing.html` | 원음 따라 말하기, 억양(음높이) 곡선 비교 — 기능을 다듬고 있습니다 |
| 실시간 전사기 | `live-transcriber.html` | 원음(마이크·음성 파일·다른 탭 소리)을 실시간으로 받아 적고 숫자·고유명사·용어·관용구 강조, 핵심어만 보기, 번역어 병기 (PC Chrome·Edge) |

## 자동 피드백
- **유창성**: 포즈(소리 크기로 측정), 필러, 반복·말 고침, 발화 속도, 시작 지연
- **내용**: AI가 원문과 대조해 누락·오역·표현·문법·첨가·숫자·고유명사를 나눠 지적.
  음성인식이 잘못 적은 것으로 보이는 차이는 ‘인식오류의심’으로 따로 두고 집계에서 제외

## 개인정보
녹음과 분석은 사용자의 브라우저 안에서 처리되며 이 사이트로 전송되지 않습니다.
전사·AI 피드백에 API(Google Gemini, Anthropic Claude)를 쓰는 경우에만 해당 회사로 음성 또는 텍스트가 전송되며, API 키는 사용자의 브라우저에만 저장됩니다.

## 개발 배경
- **순차통역·동시통역**: 개발자의 통번역 교육 연구에 기반합니다. 여기에는 연구책임자로 수행한 한국연구재단 일반공동연구(NRF-2021S1A5A2A03062819, 2021–2024)에서 공학 연구진과 함께 개발한 TalkTrack과, 주발명자로 참여한 관련 특허의 아이디어가 포함됩니다. 이 연구와 특허는 공동연구자·공동발명자와 함께 이룬 성과입니다.
- **실시간 전사기·문장구역·전문용어·숫자·쉐도잉**: 기존 연구와 국내외 유사 도구를 살펴보고, 수업에 필요한 기능을 정리했습니다.

사이트 내 도구는 모두 TalkTrack이나 다른 도구의 코드·데이터를 참고하거나 사용하지 않았으며, 연구자가 수업 환경에 맞게 생성형 AI(ChatGPT, Claude)를 활용해 새로 구축했습니다. 기능·교육 설계와 피드백 기준은 저자(이주리애)가 정했습니다.

## 인용
이주리애 (2026). *JULIET'S LAB 통역 연습 및 보조 도구* (버전 2026-11-29) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24651163

- 모든 버전을 가리키는 DOI: [10.5281/zenodo.24651163](https://doi.org/10.5281/zenodo.24651163)
- 버전 2026-11-29의 DOI: [10.5281/zenodo.24651164](https://doi.org/10.5281/zenodo.24651164)

(GitHub 오른쪽의 ‘Cite this repository’ 버튼으로 APA·BibTeX 형식을 받을 수 있습니다.)

## 이용 조건
© 2026 이주리애. [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.ko) — 출처를 밝히면 비영리 목적으로 이용·공유할 수 있으나, **상업적 이용과 수정·변형 배포는 허용하지 않습니다.** 자세한 내용은 `LICENSE`를 보세요.
CC BY-NC-ND 4.0은 이 웹 도구의 저작물에 대한 이용 조건이며, 관련 특허권 등 다른 권리에는 적용되지 않습니다.
