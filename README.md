# PPT Agent

발표 기획부터 검증까지 도와주는 PPT 자동 제작기입니다.
An AI helper that plans, checks, and builds your presentation.

주제, 목적, 청중을 적으면 구조를 짜고 품질을 점검한 뒤, PowerPoint에서 바로 고칠 수 있는 `.pptx`를 만듭니다.
Give it a topic, goal, and audience. It drafts the deck, runs a quality loop, then exports an editable `.pptx`.

API 키 없이도 데모 모드로 바로 받아볼 수 있습니다. 키가 있으면 실제 AI로 생성합니다.
Try it in demo mode without an API key. With a key, it generates with a real model.

**저장소 · Repository**  
https://github.com/flwrsnow/ppt-agent

---

## 이렇게 만들어요 · Make a deck

| 단계 · Step | 한국어 | English |
| --- | --- | --- |
| 1. 입력 · Brief | 발표 주제, 목적, 대상 청중을 적습니다. 참고 URL이 있으면 스타일 힌트로 쓸 수 있습니다. | Enter the topic, goal, and audience. An optional URL can hint at colors and layout. |
| 2. 생성 · Generate | AI가 목차와 슬라이드 구조를 만들고, 검증 루프로 고친 뒤 `.pptx`로 내보냅니다. | The AI builds an outline and slide structure, revises through a critique loop, then exports `.pptx`. |
| 3. 받기 · Download | 미리보기를 확인하고 PowerPoint에서 열어 편집합니다. | Preview the result and open it in PowerPoint to edit. |

---

## 기능 요약 · Features

| 기능 · Feature | 한국어 | English |
| --- | --- | --- |
| 진짜 PPTX · Real PPTX | 이미지가 아닙니다. 텍스트·도형·표를 고칠 수 있는 파일입니다. | Not a flat image. Text, shapes, and tables stay editable. |
| 검증 루프 · Critique loop | 생성 → 검증 → 수정을 반복해 점수가 나올 때까지 다듬습니다. | Generate, critique, and revise until the score is good enough. |
| 데모 모드 · Demo mode | API 키 없이 샘플로 바로 다운로드할 수 있습니다. | Download a sample deck without an API key. |
| BYOK | 브라우저나 서버 환경변수로 OpenAI 키를 넣을 수 있습니다. | Bring your own OpenAI key in the UI or via server env. |
| 교체 가능한 LLM · Swappable LLM | `LLMProvider`로 OpenAI 등을 바꿀 수 있습니다. | Swap models through the `LLMProvider` interface. |

---

## 로컬에서 실행 · Run locally

Node.js 18+ 가 필요합니다.
Node.js 18+ is required.

```bash
cd ppt-agent
npm install
cp .env.local.example .env.local   # 선택 · optional
npm run dev
```

http://localhost:3000 을 엽니다.
Open http://localhost:3000.

```bash
npm run build
npm start
```

---

## 환경변수 · Environment

`.env.local` 예시는 다음과 같습니다.
An example `.env.local` looks like this.

```env
# 없으면 데모 모드 · omit for demo mode
OPENAI_API_KEY=sk-proj-your-key-here

# 기본 · default: gpt-4o-mini
# OPENAI_MODEL=gpt-4o-mini

# 검증·수정 최대 횟수 · max revision rounds (default 2, max 3)
# MAX_REVISION_ITERATIONS=2
```

| 변수 · Variable | 필수 · Required | 설명 · Description |
| --- | --- | --- |
| `OPENAI_API_KEY` | 선택 · Optional | 없으면 데모 모드입니다. · Demo mode without it. |
| `OPENAI_MODEL` | 선택 · Optional | 기본 `gpt-4o-mini`입니다. · Defaults to `gpt-4o-mini`. |
| `ENABLE_VISION_STYLE` | 선택 · Optional | URL 캡처 후 Vision 스타일 분석입니다. · Vision style from a captured URL. |

URL 참조 스타일을 쓰려면 Chromium이 필요합니다.
URL style hints need Chromium once.

```bash
npx playwright install chromium
```

---

## 생성 파이프라인 · Pipeline

| 단계 · Step | 한국어 | English |
| --- | --- | --- |
| 분석 · Analyze | 목적·핵심 메시지·목차를 정리합니다. | Pulls out the goal, message, and outline. |
| 구조 · Spec | 슬라이드별 JSON을 만들고 Zod로 검증합니다. | Builds a per-slide JSON spec and validates with Zod. |
| 검증 · Critique | 주제·흐름·밀도 등 7항목을 0–100점으로 봅니다. | Scores seven checks (topic, flow, density, and more) from 0–100. |
| 수정 · Revise | 85점 미만이면 고치고 다시 검증합니다. 기본 2회, 최대 3회입니다. | Below 85, it revises and rechecks. Default 2 rounds, max 3. |
| 렌더 · Render | PptxGenJS로 `.pptx`를 만듭니다. | Renders a `.pptx` with PptxGenJS. |

---

## 구성 · Stack

Next.js(App Router)·TypeScript·Tailwind입니다. PPT는 PptxGenJS, 검증은 Zod, 스트리밍은 SSE를 씁니다.
Next.js (App Router), TypeScript, and Tailwind. Decks use PptxGenJS, validation uses Zod, and progress streams over SSE.

---

## 라이선스 · License

MIT
