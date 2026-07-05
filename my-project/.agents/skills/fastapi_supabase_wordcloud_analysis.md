# Skill — FastAPI Supabase Wordcloud Analysis

## 사용 시점

네이버 블로그 수집, 형태소 분석, 워드클라우드 데이터 생성, Supabase 저장 기능을 구현할 때 사용한다.

## 목표

Next.js에서 요청한 검색어를 FastAPI가 받아 분석하고, 결과를 Supabase에 저장한 뒤 Next.js가 결과를 조회할 수 있게 만든다.

## API 기본 흐름

1. Next.js에서 검색어 입력
2. FastAPI `POST /wordcloud/analyze` 호출
3. 사용자 토큰 또는 구독 상태 확인
4. `wordcloud_jobs` 생성
5. 네이버 Search API 호출
6. 상위 블로그 20개 링크 수집
7. 본문 수집
8. KoNLPy 또는 fallback analyzer로 명사 추출
9. 불용어 제거
10. 단어 빈도 계산
11. 결과 JSON 저장
12. 필요 시 워드클라우드 이미지 저장
13. job status 업데이트

## API 엔드포인트

### POST /wordcloud/analyze

역할:

- 로그인 사용자 확인
- 토큰 또는 구독 상태 확인
- 분석 job 생성
- 분석 작업 시작

요청:

```json
{
  "keyword": "천안 화장실 청소"
}
```

응답:

```json
{
  "jobId": "string",
  "status": "pending"
}
```

### GET /wordcloud/jobs/{job_id}

역할:

- 분석 상태 조회
- 완료 시 결과 반환

### GET /wordcloud/history

역할:

- 현재 사용자의 분석 히스토리 목록 반환

### GET /wordcloud/history/{job_id}

역할:

- 과거 분석 결과 상세 반환

### POST /payments/mock-success

역할:

- mock 결제 성공 처리
- 토큰 충전 또는 구독 상태 업데이트

## Supabase 테이블

- `profiles`
- `wordcloud_jobs`
- `wordcloud_sources`
- `payments`
- `token_transactions`

## 분석 결과 JSON 기준

```json
{
  "keyword": "천안 화장실 청소",
  "createdAt": "2026-07-05T12:00:00+09:00",
  "requestedBlogCount": 20,
  "collectedBlogCount": 17,
  "failedBlogCount": 3,
  "words": [
    { "text": "청소", "count": 42 },
    { "text": "화장실", "count": 39 }
  ],
  "sources": [
    {
      "title": "블로그 제목",
      "url": "https://...",
      "status": "success"
    }
  ]
}
```

## 실패 처리

반드시 처리할 실패 상황:

- 네이버 API 키 없음
- 네이버 API 호출 실패
- 검색 결과 없음
- 블로그 본문 수집 실패
- iframe 구조 변경
- 접근 제한
- timeout
- 빈 본문
- KoNLPy / JPype / JVM 오류
- 토큰 부족
- Supabase 저장 실패

## fallback 원칙

- 네이버 API 키가 없으면 mock search data를 사용한다.
- KoNLPy가 실패하면 fallback analyzer를 사용한다.
- 워드클라우드 렌더링이 실패하면 막대그래프와 단어 빈도 테이블을 먼저 보여준다.

## 보안 원칙

- Supabase service role key는 FastAPI 서버에서만 사용한다.
- 프론트엔드에 service role key를 노출하지 않는다.
- 네이버 API 키를 클라이언트에 노출하지 않는다.
- 사용자별 데이터 접근은 RLS와 서버 검증을 함께 고려한다.
