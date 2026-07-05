# Rule 02 — Git Commit and Push Policy

## 기본 원칙

커밋은 의미 있는 검증 단위로 만든다.  
푸시는 작업 손실을 줄이고 리뷰 가능한 상태를 만들기 위해 자주 수행한다.

## Commit 해야 하는 시점

- 프로젝트 초기 세팅 완료
- `spec.md` 생성
- clarify로 요구사항 수정
- `plan.md` 생성
- `tasks.md` 생성
- task 하나 구현 완료
- 테스트 통과
- 리뷰 수정 완료
- 최종 검증 중 수정사항 발생

## Commit하지 않는 시점

- 브랜치만 만든 상태
- 브레인스토밍만 채팅에서 한 상태
- RED 단계, 즉 실패하는 테스트만 있는 상태
- 리뷰만 받고 아직 수정하지 않은 상태
- 최종 검증 결과 수정사항이 없는 상태

## Push 해야 하는 시점

- 최초 feature branch에 문서가 생긴 뒤
- spec/plan/tasks 생성 후
- task 1~3개 완료 후
- 초보자는 task 하나 완료할 때마다 push
- 리뷰 수정 완료 후
- PR 만들기 전

## 기능 브랜치 생성

```bash
git checkout main
git pull
git checkout -b feature/<feature-name>
```

브랜치 생성만으로는 보통 commit하지 않는다.

## Spec 문서 커밋

```bash
git add .specify
git commit -m "spec: define <feature-name>"
git push -u origin feature/<feature-name>
```

## Plan 문서 커밋

```bash
git add .specify
git commit -m "plan: add <feature-name> implementation plan"
git push
```

## Tasks 문서 커밋

```bash
git add .specify
git commit -m "tasks: break down <feature-name> implementation"
git push
```

## 구현 커밋

```bash
npm test
npm run lint
npm run build
pytest

git add .
git commit -m "feat: add <feature-name> API"
git push
```

## 리팩터링 커밋

```bash
npm test
pytest

git add .
git commit -m "refactor: simplify <feature-name> logic"
git push
```

## 리뷰 수정 커밋

```bash
git add .
git commit -m "fix: address review findings for <feature-name>"
git push
```

## 커밋 메시지 타입

- `chore:` 초기 세팅, 환경 설정
- `docs:` 문서
- `spec:` 요구사항 명세
- `plan:` 기술 계획
- `tasks:` 작업 목록
- `feat:` 기능 구현
- `fix:` 버그 수정
- `refactor:` 동작 변경 없는 구조 개선
- `test:` 테스트 추가/수정
- `style:` UI 스타일 수정

## 완료 전 상태 확인

```bash
git status
```

working tree가 clean인지 확인한다.
