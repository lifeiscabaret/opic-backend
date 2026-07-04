# OPIc AI Trainer — Backend

OPIc(오픽) 스피킹 시험을 AI로 연습할 수 있는 웹 서비스의 **백엔드 API 서버**입니다.
사용자의 음성 답변을 텍스트로 변환(STT)하고, OpenAI 기반으로 **한국어 첨삭 피드백**을 생성하며,
질문 음성(TTS)과 **AI 아바타 영상**을 제공하는 역할을 담당합니다.

> 프론트엔드 레포: [`opic-frontend`](https://github.com/lifeiscabaret/opic-frontend)
> 백엔드 레포(현재): [`opic-backend`](https://github.com/lifeiscabaret/opic-backend)

---

## 주요 기능

| 기능 | 설명 | 사용 기술 |
|------|------|-----------|
| **AI 답변 첨삭 (Review)** | 사용자의 영어 답변을 유창성·문법·어휘·내용 충실도 4개 기준으로 평가하고, OPIc 등급(IM1/IM2/IH/AL) 추천과 함께 **한국어 피드백**을 JSON으로 반환 | OpenAI `gpt-4o-mini` |
| **STT (음성 → 텍스트)** | 녹음된 답변 오디오 파일을 업로드받아 텍스트로 변환 | OpenAI `gpt-4o-transcribe` |
| **TTS (텍스트 → 음성)** | 질문 텍스트를 음성으로 합성해 스트리밍(iOS Safari 호환 Range 요청 지원) | OpenAI `gpt-4o-mini-tts` |
| **AI 아바타 영상** | 미리 생성한 질문 아바타 영상(mp4)을 서빙 | D-ID `/talks` API |
| **자유 질의 (Ask)** | OPIc 코치 컨셉의 자유 대화형 응답 | OpenAI `gpt-4o-mini` |

---

## 아키텍처

```
[ Frontend (Netlify / AWS Amplify) ]
              │  HTTPS
              ▼
[ Backend  (Express, Node 18 ESM) ]  ← 이 레포
   ├─ /ask       자유 질의 (GPT)
   ├─ /review    답변 첨삭 → JSON 피드백 (GPT)
   ├─ /tts       질문 음성 합성 → in-memory 저장 후 URL 반환
   ├─ /stt       답변 음성 → 텍스트
   ├─ /media/tts/:id   TTS 오디오 스트리밍 (Range 지원)
   └─ /video/:id       미리 생성된 아바타 mp4 서빙
              │
              ▼
[ OpenAI API ]   [ D-ID API ]
```

- **In-memory 미디어 스토어**: TTS 결과물을 디스크가 아닌 메모리(`Map`)에 TTL(기본 1시간)로 보관하고, 만료된 항목을 주기적으로 정리합니다. 별도 스토리지 없이 서버리스/컨테이너 환경에서 가볍게 동작하도록 설계했습니다.
- **CORS 화이트리스트**: `ALLOWED_ORIGINS` 환경변수로 허용 도메인을 제어(미설정 시 기본값 사용).
- **Keep-Alive 에이전트**: 외부 API 왕복 지연을 줄이기 위해 http/https Keep-Alive 에이전트 적용.

---

## 기술 스택

- **Runtime**: Node.js 18+ (ESM, `"type": "module"`)
- **Framework**: Express 4
- **AI**: OpenAI SDK v4 (GPT / TTS / Whisper 계열), D-ID `/talks`
- **Upload**: Multer (메모리 스토리지, 최대 25MB)
- **배포**: Docker (`node:18-alpine`) → AWS App Runner (`0.0.0.0:8080` 바인딩)

---

## API 명세

### `POST /review` — 답변 첨삭 (핵심 기능)
```jsonc
// Request
{
  "questionId": "intro_01",
  "questionText": "Tell me about yourself.",
  "answerText": "Hi, my name is ...",
  "targetLevel": "IH"        // "IM1" | "IM2" | "IH" | "AL"
}
// Response
{
  "questionId": "intro_01",
  "targetLevel": "IH",
  "fluency": "...",          // 한국어 피드백
  "grammar": "...",
  "vocab": "...",
  "taskAchievement": "...",
  "score": 4,                // 1~5
  "overallFeedback": "...",
  "recommendedLevel": "IH"
}
```

### `POST /stt` — 음성 → 텍스트
`multipart/form-data`, 필드명 `file` (audio/webm 등) → `{ "text": "..." }`

### `POST /tts` — 텍스트 → 음성
`{ "text": "...", "voice": "sage" }` → `{ "audioUrl": "…/media/tts/:id", "provider": "openai" }`

### `POST /ask` — 자유 질의
`{ "question": "..." }` → `{ "answer": "..." }`

### 기타
- `GET /media/tts/:id` — TTS 오디오 스트리밍 (HTTP Range 지원, iOS Safari 대응)
- `GET /video/:id` — 아바타 영상 mp4 서빙
- `GET /health`, `GET /api/health` — 헬스체크 & 라우트/오리진 확인

> 모든 라우트는 `/xxx` 와 `/api/xxx` 두 경로를 동시에 지원합니다.

---

## 로컬 실행

```bash
# 1) 의존성 설치
npm install

# 2) 환경변수 설정 (.env)
cp .env.example .env   # 아래 항목 채우기

# 3) 실행
npm start              # node server.js → http://localhost:8080
```

### 환경변수

| 변수 | 필수 | 설명 |
|------|:---:|------|
| `OPENAI_API_KEY` | ✅ | OpenAI API 키 |
| `D_ID_API_KEY` | ✱ | D-ID API 키 (아바타 영상 생성 스크립트에서 사용) |
| `ALLOWED_ORIGINS` | ✱ | CORS 허용 도메인(콤마 구분). 미설정 시 기본값 사용 |
| `PORT` | ✱ | 기본 8080 |
| `TTS_MODEL` / `TTS_VOICE` | ✱ | 기본 `gpt-4o-mini-tts` / `sage` |
| `STT_MODEL` | ✱ | 기본 `gpt-4o-transcribe` |
| `MEDIA_TTL_MS` | ✱ | TTS 미디어 보관 시간(ms), 기본 1시간 |

---

## 배포 (Docker / AWS App Runner)

```bash
docker build -t opic-backend .
docker run -p 8080:8080 --env-file .env opic-backend
```
- `node:18-alpine` 기반, `EXPOSE 8080`
- App Runner 크래시 방지를 위해 **OpenAI 클라이언트 지연 초기화** 및 **`0.0.0.0` 바인딩** 적용

---

## 아바타 영상 파이프라인 (배치 스크립트)

질문별 아바타 영상은 서비스 요청 시마다 생성하지 않고, **사전에 배치로 만들어 mp4로 서빙**하여 응답 지연과 비용을 줄였습니다.

| 스크립트 | 역할 |
|----------|------|
| `create-videos.js` | D-ID `/talks`로 질문 영상 생성 요청 (실행당 상한 제한) → `talks-result.json` 기록 |
| `check-talk.js` | 특정 talk id의 생성 상태/결과 URL 조회 |
| `download-videos.js` | 완료된 영상 result URL을 받아 `videos/*.mp4`로 저장 |

`questions.json`에 survey/intro/주제별(여행·영화·음악·운동 등) 질문이 정의되어 있고, 이에 대응하는 영상이 `videos/`에 저장되어 `/video/:id`로 서빙됩니다.

---

## 작업 기록 (개발 타임라인)

프로젝트는 2025년 8월부터 단계적으로 개발·안정화되었습니다. 주요 마일스톤:

### 1. 초기 구축 (2025.08)
- Express 서버 기본 셋업, 헬스 라우트 및 `PORT` 환경변수 처리
- OpenAI + D-ID 연동 기반의 초기 서버 구조 작성
- D-ID 인증 방식 이슈 해결 (`Bearer` → `Basic` 인증으로 전환하여 401 오류 수정)

### 2. TTS/STT 도입 및 크로스 브라우저 안정화 (2025.08)
- OpenAI `tts-1` 기반 `/tts` 엔드포인트 + in-memory 미디어 서버 구현
- **iOS Safari 재생 호환성** 개선 (HTTP Range 스트리밍 대응)
- ElevenLabs TTS 실험 → 차단/불안정 상황 대비 **OpenAI TTS 폴백** 로직 추가
- 잘못된 voice 이름 자동 정규화 및 화이트리스트 폴백 처리
- TTS/STT 안정성 강화, **질문 오디오 종료 후 타이머 시작** 등 UX 동기화

### 3. 아바타 & 프록시 아키텍처 (2025.09)
- D-ID API 기반 실시간 아바타 스피치 구현 및 스트림 생성 과정 안정화
- OpenAI/D-ID 호출을 **백엔드 프록시**로 통합 (키 노출 방지 및 CORS 정리)
- GPT / TTS / Whisper 라우트 정비

### 4. 배포 안정화 (2025.09)
- 의존성 정리 및 서버 기능 개선
- **AWS App Runner 크래시 해결**: OpenAI 클라이언트 지연 초기화 + `0.0.0.0` 바인딩

### 5. 리뷰(첨삭) 기능 & 리팩터링 (2025.11 ~ 2025.12)
- D-ID `/talks` 통합 테스트 라우트 추가 (아바타 영상 배치 생성 기반 마련)
- **백엔드 리팩터링 + `/review` 첨삭 API 신설** + TTS/STT 재안정화 + 영상 스크립트 추가
- **한국어 피드백 생성** 기능 완성 (4개 평가 기준 + OPIc 등급 추천, JSON 강제 출력)

### 6. 운영 (2026.04)
- 신규 배포 도메인(origin) 추가

---

## 레포 구조

```
backend/
├─ server.js           # 메인 서버 (ESM) — 실제 운영 엔트리포인트
├─ index.js            # 초기 CommonJS 버전 (레거시 참고용)
├─ questions.json      # OPIc 질문 뱅크
├─ create-videos.js    # D-ID 아바타 영상 생성 배치
├─ check-talk.js       # talk 상태 조회
├─ download-videos.js  # 완성 영상 다운로드
├─ videos/             # 사전 생성된 아바타 mp4
├─ Dockerfile
└─ package.json
```
