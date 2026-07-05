# Rule 00 — Project Stack and Boundaries

## 목적

이 Rule은 프로젝트의 기술 스택과 구현 경계를 고정한다. Codex는 이 파일을 기준으로 임의의 스택 변경이나 과도한 재설계를 피해야 한다.

## 고정 기술 스택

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

### Backend

- Python
- FastAPI
- Pydantic
- httpx 또는 requests
- BeautifulSoup4
- KoNLPy
- Okt
- JPype / JVM
- Python wordcloud
- FastAPI BackgroundTasks

### Database / Auth / Storage

- Supabase Auth
- Supabase PostgreSQL
- Supabase Storage
- Supabase Row Level Security

### Payment

- MVP에서는 mock payment만 구현한다.
- 실제 결제 연동은 추후 결정한다.
- Toss Payments는 후보로만 남긴다.

## 구현 경계

### 반드시 지킬 것

- 분석 로직은 FastAPI에 둔다.
- Next.js API Route에 크롤링, KoNLPy 분석, 워드클라우드 생성 로직을 몰아넣지 않는다.
- Supabase service role key는 서버에서만 사용한다.
- 프론트엔드는 Supabase anon key만 사용한다.
- 네이버 API 키는 환경 변수로 관리한다.
- `.env.example`을 유지한다.
- 배포 플랫폼에 종속적인 코드를 작성하지 않는다.

### 하지 말 것

- 기존 프로젝트를 통째로 재작성하지 않는다.
- 사용자가 정하지 않은 배포 방식을 임의로 확정하지 않는다.
- 실제 결제 연동을 임의로 구현하지 않는다.
- 차단 회피, 우회 크롤링, 과도한 요청 코드를 작성하지 않는다.
- API 키를 코드에 하드코딩하지 않는다.

## 권장 구조

기존 구조가 없거나 초기화 단계라면 아래 구조를 기준으로 한다.

```txt
project-root/
  apps/
    web/
      app/
      components/
      lib/
      hooks/
      types/
      styles/
    api/
      app/
        main.py
        routers/
        services/
        models/
        schemas/
        analyzers/
        crawlers/
        core/
      requirements.txt
  supabase/
    migrations/
    seed.sql
  docs/
    api.md
    database.md
  .env.example
  README.md
```

이미 구조가 존재한다면 위 구조로 강제 변경하지 말고, 현재 구조에 맞춰 필요한 부분만 추가한다.
