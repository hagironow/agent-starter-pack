# Agent Starter Pack

> Claude Code 에이전트 4종이 프로젝트 초기 방향을 잡아줍니다.
> 비전, 페르소나, 포지셔닝, 디자인 토큰까지 — 대화만으로 완성.

## 왜 필요한가

프로젝트를 시작할 때 가장 어려운 건 코딩이 아니라 **방향 설정**입니다.

- "누가 쓸 건데?"
- "경쟁 제품이랑 뭐가 다른데?"
- "지금 만들어야 하는 건 뭐고, 나중에 할 건 뭔데?"

이 질문들에 답하지 않으면, 만들다가 방향을 잃습니다.

**Agent Starter Pack**은 이 과정을 AI 에이전트가 인터뷰 형식으로 도와줍니다.
6개 질문에 답하면 제품 방향 문서가 자동으로 만들어지고,
그 문서를 근거로 이후 기능 기획/개발/디자인 에이전트가 일관된 판단을 내립니다.

---

## 빠른 시작

### 1. 복사

프로젝트 루트에 다음 폴더/파일을 복사하세요:

```
.claude/agents/     → 에이전트 프롬프트 4종
docs/product/       → 제품 방향 문서 템플릿 6종
docs/design/        → 디자인 시스템 가이드
docs/specs/         → 사양 산출 폴더
tokens.css          → 디자인 토큰
CLAUDE.md           → 에이전트 설정
```

또는 전체 레포를 클론:
```bash
git clone https://github.com/YOUR_USERNAME/agent-starter-pack.git
cp -r agent-starter-pack/{.claude,docs,tokens.css,CLAUDE.md} ./your-project/
```

### 2. PO 에이전트로 방향 설정

Claude Code에서:
```
"프로젝트 방향 잡아줘"
```

PO 에이전트가 6개 질문을 던집니다:
1. 어떤 프로젝트인가요?
2. 핵심 문제는?
3. 타겟 사용자는?
4. 경쟁/대안은?
5. 차별점은?
6. 사업 모델은?

답하면 `docs/product/` 에 6개 문서가 자동 생성됩니다.

### 3. Design 에이전트로 컬러 설정

```
"디자인 토큰 세팅해줘"
```

**프라이머리 컬러 하나만 선택하면** `tokens.css`가 라이트/다크 모드 포함 완성됩니다.

### 4. 개발 시작

이후부턴 이 워크플로우로 기능을 추가합니다:

```
새 기능 요청
  → PO (게이트 체크: vision/non-goals/persona 정렬?)
  → Planner (사양 작성)
  → Developer + Design (구현)
```

---

## 에이전트 구성

| 에이전트 | 모델 | 역할 |
|---------|------|------|
| **po** | Opus | 제품 방향 설정 + 게이트키퍼 + 회의 소집 + 로드맵 |
| **planner** | Sonnet | 기능 사양/UX 흐름 기획 |
| **developer** | Sonnet | 데이터/API/로직 구현 (UI 제외) |
| **design** | Sonnet | 디자인 토큰 세팅 + UI 구현 |

## 산출물

PO 에이전트가 자동 생성하는 문서들:

| 문서 | 내용 |
|------|------|
| `vision.md` | 한 줄 비전, 핵심 통찰, 북극성 |
| `positioning.md` | 포지셔닝, 타겟, 특장점, 안티 포지션 |
| `personas.md` | 1차/2차/안티 페르소나 |
| `non-goals.md` | 안 할 것 목록 (게이트키퍼) |
| `scenarios.md` | 핵심 사용 시나리오 |
| `core-concepts.md` | 도메인 용어 정의 |

## 특징

- **프레임워크 무관** — React, Vue, Svelte, Next.js, Astro... 아무거나
- **패키지 설치 불필요** — 마크다운 파일 + CSS 파일만
- **프라이머리 컬러 하나면 충분** — 나머지 시맨틱 토큰은 자동 도출
- **게이트키퍼 내장** — non-goals와 충돌하는 기능 요청은 PO가 걸러줌
- **PRE-FLIGHT 강제** — developer/design은 기존 코드 grep 후 작업 시작

## 요구사항

- [Claude Code](https://claude.ai/code) (CLI, VS Code 확장, 또는 웹)
- 그 외 없음

---

*Made with Claude Code*
