# Writer Studio

OpenRouter·Google Gemini API를 연동한 모바일 우선 소설 집필·퇴고 보조 웹앱입니다. 별도 서버나 빌드 없이 `index.html` 한 파일로 동작하며 GitHub Pages에서 바로 열 수 있습니다.

## 주요 기능

- **모드 전환**: 작업실 상단에서 `🔥 비검열/성인물 (OpenRouter)` ↔ `✨ 일반/장문 무료 (Google Gemini)` 세그먼트 버튼으로 엔진을 바꿔 씁니다.
- **작업실**: 원고 입력(글자 수 실시간 표시) → `문장 다듬기` / `이어 쓰기` / `묘사·텐션 늘리기` / `대화·지문 손보기` 원클릭 실행, 자유 지시 실행, 스트리밍 결과 표시, 원본 덮어쓰기·이어 붙이기·복사하기. 적용된 설정집에 `현재까지 글`이 있으면 상단 설정집 칩 아래에 `📖 앞 내용 보기 (N자)` 버튼과 `앞 내용도 AI에게 같이 참고시키기` 체크박스(기본 켜짐)가 나타나고, 버튼을 누르면 그 자리에서 펼쳐 읽으며 키워드 검색(일치 개수 표시)·맨 위로/맨 아래로 이동을 할 수 있습니다.
- **설정집**: 작품별 등장인물·관계·문체 규칙·`현재까지 글` 저장(브라우저 localStorage), 작업실 프리셋으로 시스템 프롬프트에 자동 반영, JSON 내보내기/가겨오기. `현재까지 글`은 텍스트 붙여넣기나 `.txt` 파일 불러오기(UTF-8, EUC-KR·UTF-16 폴백)로 넣을 수 있고, 저장하면 AI 호출 시 `[지금까지의 글 / 앞 내용]` 블록으로 함께 전달됩니다(15,000자 초과 시 가장 최근 15,000자만 전달). 작품 탭에는 `· 본문 3,400자`처럼 글자 수가 표시됩니다.
- **설정(OpenRouter)**: OpenRouter API 키(비밀번호 마스킹·표시 토글·지우기), 모델 선택(직접 입력 포함)
- **설정(Google Gemini)**: Google Gemini API 키(비밀번호 마스킹·표시 토글·지우기, 별도 localStorage 키), Gemini 모델 선택(`gemini-2.5-flash` 추천 / `gemini-2.5-pro` / 직접 입력)
- 공통: Temperature(0.3–1.3), Max Tokens, 추가 시스템 지시문
- **사용법**: OpenRouter 가입·키 발급·크레딧 안내와 Google AI Studio 무료 Gemini API 키 발급 4단계 안내(카드 등록 불필요)
- **프라이버시**: `🔒 내 기기에만 저장 · 타인 열람 불가` 배지 표시. API 키·설정·설정집·원고는 모두 사용자의 브라우저 localStorage에만 저장되며 외부 서버 DB가 없습니다(같은 주소로 들어온 다른 사람에게는 빈 화면만 보임).
- 다크/라이트 테마 전환

## 사용 방법

- **무료 Gemini 모드**: https://aistudio.google.com/apikey 에서 `Create API key` → 복사 → ⚙ 설정 → Google Gemini API 키에 붙여넣기 → 작업실 상단에서 `✨ 일반/장문 무료 (Google Gemini)` 선택.
- **OpenRouter 모드**: https://openrouter.ai/keys 에서 API 키를 발급해 ⚙ 설정 → OpenRouter API 키에 붙여넣고 모델을 고릅니다.

## 배포

`main` 브랜치 루트를 GitHub Pages로 게시합니다. `index.html`을 수정해 커밋·푸시하면 자동 반영됩니다.
