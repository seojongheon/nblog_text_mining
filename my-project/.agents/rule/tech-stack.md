# Tech Stack Rules — Naver Blog Wordcloud Web Service

## Purpose

This rule fixes the project technology stack and the implementation boundaries for the Naver blog wordcloud service. Follow it when creating specs, UI, APIs, database access, tests, and documentation.

The product analyzes the top Naver blog results for a user keyword, extracts frequently used words from collected post bodies, and shows the result as a wordcloud, bar chart, table, and saved history.

## 1. Repository Shape

Use a monorepo-style structure unless an existing codebase already defines a compatible layout.

```txt
project-root/
  apps/
    web/                 # Next.js frontend
    api/                 # FastAPI analysis API
  supabase/
    migrations/          # DB migrations, only with user approval
  docs/
  .env.example
  README.md
```

Do not force a full restructure of existing code. Add only the folders needed for the current task.

## 2. Frontend Stack

The web app uses:

- Next.js App Router
- TypeScript
- React
- Tailwind CSS
- shadcn/ui
- lucide-react
- TanStack Query or SWR
- React Hook Form
- Zod
- Recharts
- react-wordcloud or a d3-cloud based library

Frontend responsibilities:

- Landing page
- Login and signup pages
- Payment and payment success pages
- Dashboard shell and sidebar
- New wordcloud extraction page
- Analysis progress and result pages
- History list and history detail pages
- Guide page for Place and blog users
- My page / profile page

Rules:

- Use Server Components by default.
- Use Client Components only for browser state, forms, events, polling, or chart/wordcloud rendering.
- Keep crawling, KoNLPy, word frequency analysis, and wordcloud image generation out of Next.js API routes.
- Render charts from saved frequency JSON whenever possible.
- Show all generated dates and times clearly in Korea time.
- When Figma exists, treat it as the UI source of truth for layout, spacing, color, and typography.

## 3. Backend / Analysis API Stack

The analysis server uses:

- Python
- FastAPI
- Pydantic
- httpx or requests
- BeautifulSoup4
- KoNLPy
- Okt
- JPype / JVM
- Python wordcloud
- Python Counter or pandas
- FastAPI BackgroundTasks for MVP jobs

FastAPI responsibilities:

- Receive analysis requests.
- Verify user access, token balance, or subscription status.
- Create and update wordcloud jobs.
- Call Naver Search API.
- Collect up to 20 top blog links.
- Attempt blog body collection with timeout and failure handling.
- Clean text.
- Extract nouns with KoNLPy Okt when available.
- Use a fallback analyzer when KoNLPy, JPype, or JVM is unavailable.
- Remove stopwords.
- Calculate word frequencies.
- Prepare wordcloud and bar chart data.
- Save results and source links.
- Manage job status.

Rules:

- Use BackgroundTasks for MVP only.
- Leave TODOs for Redis + Celery or RQ if job volume grows.
- Treat partial crawling failure as a normal path, not an exceptional edge case.
- Do not implement aggressive scraping, block evasion, login bypass, or excessive retry behavior.
- If Naver credentials are missing, use mock search data in development.

## 4. Supabase Stack

Use Supabase for:

- Supabase Auth
- Supabase PostgreSQL
- Supabase Storage when wordcloud images are needed
- Row Level Security

Core tables expected by the product:

- `profiles`
- `wordcloud_jobs`
- `wordcloud_sources`
- `payments`
- `token_transactions`

Rules:

- Enable Row Level Security for every user-facing table.
- Users must only read and mutate their own records.
- Store analysis results so history detail pages never need to crawl again.
- Store source collection status and failure reason for each blog link.
- Keep generated timestamps and completed timestamps in the DB.
- Prefer frequency JSON as the primary visualization data.
- Use Supabase Storage only when image fallback is required.

Migration rule:

- Do not create, modify, or delete Supabase migration files without explicit user approval.
- If approval is not given, write a schema draft in `docs/database.md` instead.

## 5. Supabase Client Isolation

Frontend public variables:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_FASTAPI_BASE_URL`

Server-only variables:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

Rules:

- Use a browser Supabase client only in browser/client contexts.
- Use a request-scoped server Supabase client in Server Components, Server Actions, and Route Handlers.
- Never expose `SUPABASE_SERVICE_ROLE_KEY` to client code.
- Never add the `NEXT_PUBLIC_` prefix to service role keys.
- Keep Supabase SDK usage out of pure domain logic.
- Convert database rows through DTOs or mappers before sending data to presentation code.

## 6. Naver API And Crawling

Environment variables:

- `NAVER_CLIENT_ID`
- `NAVER_CLIENT_SECRET`

Rules:

- Use Naver Search API first for blog result discovery.
- Request up to the top 20 blog links.
- Use a reasonable timeout and basic user-agent only.
- Record failures for iframe issues, blocked access, empty body, timeout, parsing failure, or structure changes.
- Analyze only successfully collected body text.
- When credentials are missing or API calls fail in local mock mode, use mock blog links and mock body text.

## 7. Korean Text Analysis

Primary analyzer:

- KoNLPy Okt noun extraction

Fallback analyzer:

- Regex/token based Korean word frequency extraction
- Good enough to keep development flows working

Rules:

- Focus on nouns.
- Remove one-character terms.
- Remove numbers and special characters.
- Keep stopwords in a separate file.
- Make the stopword system extensible for user-defined stopwords later.
- Do not block local development just because JVM, JPype, or KoNLPy is unavailable.

## 8. Payment Stack

MVP payment behavior:

- Mock payment page
- Mock payment success API
- One-time token charge
- Subscription activation

Future candidate:

- Toss Payments

Rules:

- Do not implement real payment provider integration until explicitly requested.
- Do not hardcode real payment keys.
- On one-time payment success, increase analysis token balance.
- On subscription payment success, set subscription status to active.
- Prefer token deduction after successful analysis.
- If token deduction happens when a job starts, document the refund policy in code comments.

## 9. Environment Variables

Maintain `.env.example` with at least:

```env
# Next.js
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_FASTAPI_BASE_URL=

# Supabase Server
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# Naver
NAVER_CLIENT_ID=
NAVER_CLIENT_SECRET=

# App
APP_TIMEZONE=Asia/Seoul
MOCK_MODE=true
```

Rules:

- Never hardcode real API keys, payment keys, or Supabase keys.
- Do not commit local `.env` files.
- Keep mock mode available so the app can run without external credentials.

## 10. Testing And Verification

Frontend verification:

- Type check
- Lint
- Build
- Component or page tests when practical
- Playwright checks for important flows once UI is implemented

Backend verification:

- Unit tests for analyzers, stopword filtering, status transitions, and token policy
- API tests for FastAPI routers
- Mock Naver and Supabase in tests unless integration testing is explicitly requested

Rules:

- Write tests around pure analysis logic first.
- Keep external network calls out of default tests.
- If a required verification command cannot run, report the exact reason and remaining risk.

## 11. Deployment Boundary

Deployment is not decided yet.

Rules:

- Do not add code that assumes Vercel, Render, Railway, VPS, or Supabase Edge Functions as the final platform.
- README must describe local execution for Next.js and FastAPI separately.
- Keep the architecture portable enough to deploy the web app and API independently.

## 12. Implementation Checklist

Before finishing a tech-stack-sensitive task, check:

- Is frontend code in Next.js and analysis code in FastAPI?
- Are API keys and service keys environment-based?
- Does the app still work in mock mode?
- Are Supabase client boundaries respected?
- Is user data protected by RLS in schema or migration drafts?
- Are generated timestamps shown in Korea time?
- Are crawl failures represented in the data model and UI?
- Is KoNLPy protected by a fallback analyzer?
- Is payment still mock-only unless the user requested real integration?
- Did any migration change receive explicit user approval?
