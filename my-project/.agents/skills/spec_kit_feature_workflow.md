# Skill — Spec Kit Feature Workflow

## 사용 시점

다음 조건이면 이 Skill을 사용한다.

- 2시간 이상 걸리는 기능
- 여러 화면/API/DB가 얽힌 기능
- 실제 배포될 핵심 기능
- 인증, 결제, 분석, 크롤링, 히스토리처럼 실패 비용이 큰 기능

## 목표

Spec Kit을 사용해 구현 전 문서를 완성한다.

결과물:

- `spec.md`
- clarify 반영된 spec
- `plan.md`
- `tasks.md`

## 절차

### 1. Specify

사용자 관점에서 무엇을 만들지 정의한다.

```text
/speckit.specify
```

또는

```text
$speckit-specify
```

작성 기준:

- 구현 방법보다 사용자 요구사항에 집중한다.
- 사용자 흐름을 명확히 적는다.
- acceptance criteria를 작성한다.
- 불확실한 조건은 표시한다.

커밋:

```bash
git add .specify
git commit -m "spec: define <feature-name>"
git push -u origin feature/<feature-name>
```

### 2. Clarify

애매한 조건을 정리한다.

```text
/speckit.clarify
```

또는

```text
$speckit-clarify
```

확인할 항목 예시:

- 로그인 필요 여부
- 저장 여부
- 삭제 가능 여부
- 보관 기간
- 토큰 차감 시점
- 실패 시 환불 여부
- 관리자 권한 여부
- 모바일 UI 기준

커밋:

```bash
git add .specify
git commit -m "spec: clarify <feature-name> requirements"
git push
```

### 3. Plan

기술 계획을 작성한다.

```text
/speckit.plan
```

또는

```text
$speckit-plan
```

작성 기준:

- 기술 스택
- 아키텍처
- 데이터 흐름
- API 계약
- DB 변경 사항
- 테스트 전략
- 초보 개발자가 감당 가능한 구현 범위

커밋:

```bash
git add .specify
git commit -m "plan: add <feature-name> implementation plan"
git push
```

### 4. Tasks

구현 task를 작게 쪼갠다.

```text
/speckit.tasks
```

또는

```text
$speckit-tasks
```

중요:

- 이 단계는 건너뛰지 않는다.
- `tasks.md`는 Superpowers에게 넘기는 계약 문서다.
- task는 테스트 가능한 작은 단위로 쪼갠다.

커밋:

```bash
git add .specify
git commit -m "tasks: break down <feature-name> implementation"
git push
```

## 금지

- 이 프로젝트에서는 `/speckit.implement`를 사용하지 않는다.
- Spec Kit에게 구현까지 맡기지 않는다.
- Superpowers가 `tasks.md`를 무시하고 재계획하게 하지 않는다.
