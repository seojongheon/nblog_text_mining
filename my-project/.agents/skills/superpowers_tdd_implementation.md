# Skill — Superpowers TDD Implementation

## 사용 시점

`tasks.md`가 생성된 뒤 실제 구현을 시작할 때 사용한다.

## 목표

Superpowers workflow로 `tasks.md` 순서에 따라 TDD 기반 구현을 진행한다.

## 구현 시작 전 확인

```bash
git status
git branch
```

조건:

- feature branch에서 작업해야 한다.
- working tree가 clean이어야 한다.
- `spec.md`, `plan.md`, `tasks.md`가 있어야 한다.

## Codex 프롬프트 예시

```text
specs/<feature-id>/tasks.md를 기준으로 구현해줘.

Superpowers workflow를 사용해줘.
- 현재 feature branch 또는 worktree 상태를 확인해줘.
- tasks.md의 순서를 계약으로 보고 재계획하지 마.
- 각 task는 TDD 방식으로 진행해줘.
- 테스트가 통과한 단위에서만 commit 후보를 제안해줘.
- 마지막에는 code review를 요청하고 branch finish까지 진행해줘.
```

## TDD 절차

각 task마다 다음 순서를 따른다.

1. 실패하는 테스트 작성
2. 최소 구현
3. 테스트 통과 확인
4. 리팩터링
5. 테스트 재실행
6. commit/push

## 테스트 명령

Frontend:

```bash
npm test
npm run lint
npm run build
```

Backend:

```bash
pytest
```

## Commit 기준

RED 상태에서는 commit하지 않는다.  
GREEN 상태에서 commit한다.

예시:

```bash
git add .
git commit -m "feat: add <feature-name> API"
git push
```

리팩터링 후:

```bash
git add .
git commit -m "refactor: simplify <feature-name> logic"
git push
```

## 초보자 기준 push 전략

- task 하나 완료할 때마다 push한다.
- 최소한 task 1~3개 완료 후에는 push한다.
- PR 전에는 반드시 push한다.

## 금지

- 테스트 없이 완료 선언하지 않는다.
- tasks.md 순서를 무시하지 않는다.
- 구현 중 임의로 기술 스택을 바꾸지 않는다.
- 큰 task를 한 번에 구현하지 않는다.
