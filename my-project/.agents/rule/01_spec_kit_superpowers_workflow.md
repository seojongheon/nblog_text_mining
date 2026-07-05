# Rule 01 — Spec Kit and Superpowers Workflow

## 핵심 문장

Spec Kit은 WHAT을 담당하고, Superpowers는 HOW를 담당한다.

## 역할 구분

| 도구 | 담당 영역 | 사용 목적 |
|---|---|---|
| Spec Kit | WHAT | 무엇을 만들지 정의 |
| Superpowers | HOW | 어떻게 만들지 통제 |

## Spec Kit이 담당하는 것

- 요구사항 정의
- 사용자 관점의 명세 작성
- 애매한 조건 정리
- 기술 계획 수립
- 작업 목록 생성

## Superpowers가 담당하는 것

- 브레인스토밍
- 작업 브랜치 관리
- TDD 기반 구현
- 코드 리뷰
- 최종 검증
- 브랜치 마무리

## 규모별 사용 기준

| 작업 규모 | 예시 | 권장 방식 |
|---|---|---|
| 30분 이하, 1~3개 파일 수정 | 문구 수정, 작은 UI 수정, 간단한 버그 수정 | Codex에 바로 지시 |
| 30분~2시간, 단일 기능 또는 버그 수정 | 단일 API, 단일 컴포넌트, 작은 상태 관리 수정 | Superpowers만 사용 |
| 2시간 이상, 여러 화면/API/DB가 얽힌 기능 | 결제 흐름, 분석 히스토리, 인증 연동 | Spec Kit + Superpowers |
| 실제 배포될 핵심 기능 | 워드클라우드 분석, 토큰 차감, 결제, 크롤링 | Spec Kit + Superpowers 권장 |

## 절대 규칙

1. Spec Kit은 문서까지만 맡긴다.
2. Superpowers는 구현부터 맡긴다.
3. `/speckit.tasks`를 건너뛰지 않는다.
4. `/speckit.implement`와 Superpowers 구현을 동시에 쓰지 않는다.
5. 테스트가 통과한 단위에서만 commit/push한다.

## 표준 흐름

```text
main 세팅
→ feature branch 생성
→ Superpowers brainstorm
→ Spec Kit specify
→ Spec Kit clarify
→ Spec Kit plan
→ Spec Kit tasks
→ commit & push
→ Superpowers TDD 구현
→ task마다 테스트 통과 후 commit
→ code review
→ 최종 검증
→ push
→ PR/merge
```

## 작은 작업 예외

작은 작업에는 Spec Kit과 Superpowers를 모두 쓰면 과하다.

다음 조건이면 Codex에 바로 지시해도 된다.

- 30분 이하 예상
- 1~3개 파일 수정
- DB 변경 없음
- API 계약 변경 없음
- 인증/결제/분석 로직 영향 없음
- 배포 위험 낮음

하지만 실제 배포될 핵심 기능, 데이터 구조 변경, 결제, 인증, 분석 로직, 크롤링 로직은 반드시 Spec Kit + Superpowers 흐름을 사용한다.
