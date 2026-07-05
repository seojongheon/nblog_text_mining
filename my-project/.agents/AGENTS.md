# AGENTS.md — Wordcloud Project Coding Agent Rules

이 파일은 Codex 또는 AI 코딩 에이전트가 이 프로젝트에서 작업할 때 항상 우선 확인해야 하는 프로젝트 운영 규칙이다.

## 프로젝트 개요

이 프로젝트는 사용자가 검색어를 입력하면 네이버 상위 블로그 20개를 참조하여 본문에서 많이 사용된 단어를 수집하고, 해당 데이터를 기반으로 워드클라우드와 막대그래프를 제공하는 웹 서비스다.

핵심 사용자는 블로그 작성자, 네이버 플레이스 운영자, 로컬 마케팅 담당자다.

## 핵심 원칙

1. Spec Kit은 WHAT을 담당한다.
   - 요구사항 정의
   - 명세 작성
   - 불명확한 요구사항 정리
   - 기술 계획 수립
   - 작업 목록 생성

2. Superpowers는 HOW를 담당한다.
   - 브레인스토밍
   - 작업 브랜치 관리
   - TDD 기반 구현
   - 코드 리뷰
   - 최종 검증
   - 브랜치 마무리

3. `/speckit.implement`와 Superpowers 구현을 동시에 사용하지 않는다.
   - 이 프로젝트에서는 구현 담당을 Superpowers로 고정한다.
   - Spec Kit은 `spec.md`, `plan.md`, `tasks.md` 생성까지 담당한다.
   - 구현은 `tasks.md`를 계약처럼 보고 Superpowers workflow로 진행한다.

4. `/speckit.tasks`를 건너뛰지 않는다.
   - `tasks.md`는 구현 에이전트에게 넘기는 인계 문서다.
   - 큰 기능을 작고 검증 가능한 task로 나누는 단계이므로 반드시 생성한다.

5. 테스트가 통과한 단위에서만 commit/push한다.
   - RED 상태, 즉 실패하는 테스트만 있는 상태에서는 commit하지 않는다.
   - GREEN 상태에서 commit한다.
   - 리팩터링 후에도 테스트가 통과해야 commit한다.

## 기술 스택

### Frontend
- Next.js
- TypeScript
- React
- Tailwind CSS
- shadcn/ui
- lucide-react
- TanStack Query 또는 SWR
- React Hook Form
- Zod
- Recharts
- react-wordcloud 또는 d3-cloud 계열 라이브러리

### Backend / Analysis API
- Python
- FastAPI
- Pydantic
- httpx 또는 requests
- BeautifulSoup4
- KoNLPy
- Okt 형태소 분석기
- JPype / JVM 환경
- Python wordcloud 라이브러리
- Python Counter 또는 pandas
- FastAPI BackgroundTasks

### Database / Auth / Storage
- Supabase
- Supabase Auth
- Supabase PostgreSQL
- Supabase Storage
- Supabase Row Level Security

### Payment
- MVP 단계에서는 mock payment만 구현한다.
- 실제 결제 연동은 추후 Toss Payments 등을 고려한다.
- 배포 방식은 아직 결정하지 않는다.

## 아키텍처 원칙

- 프론트엔드는 Next.js가 담당한다.
- 분석 로직은 Next.js API Route에 넣지 말고 FastAPI에 둔다.
- 인증, DB, Storage는 Supabase를 사용한다.
- 분석 결과는 반드시 Supabase에 저장한다.
- 과거 분석 결과를 열람할 때는 다시 크롤링하지 않고 저장된 데이터를 보여준다.
- 생성 날짜와 시간은 한국 시간 기준으로 명확히 표시한다.
- 네이버 블로그 본문 수집은 실패 가능성이 높으므로 실패 처리를 전제로 설계한다.
- API 키와 service role key는 절대 클라이언트에 노출하지 않는다.

## 작업 시작 전 체크

작업 전 반드시 확인한다.

```bash
git status
git branch
```

- main 브랜치에서 직접 기능 구현하지 않는다.
- feature branch에서 작업한다.
- working tree가 지저분하면 먼저 사용자에게 알리고 정리 방향을 제안한다.

## 완료 전 체크

완료 선언 전 반드시 실제 명령을 실행하거나, 실행할 수 없는 경우 그 이유를 명확히 보고한다.

```bash
npm test
npm run lint
npm run build
pytest
git status
```

검증하지 않은 상태에서 “완료됨”이라고 말하지 않는다.
