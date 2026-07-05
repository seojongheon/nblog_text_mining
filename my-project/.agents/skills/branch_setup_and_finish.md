# Skill — Branch Setup and Finish

## 사용 시점

새 기능을 시작하거나 기능 브랜치를 마무리할 때 사용한다.

## 기능 시작 절차

main 최신화:

```bash
git checkout main
git pull
```

기능 브랜치 생성:

```bash
git checkout -b feature/<feature-name>
```

브랜치 생성만으로는 보통 commit하지 않는다.  
첫 문서 또는 코드 변경이 생긴 뒤 push한다.

## 프로젝트 초기 세팅

Spec Kit 초기화:

```bash
git checkout main
git pull
specify init . --integration codex
git add .
git commit -m "chore: initialize spec-driven workflow"
git push origin main
```

Constitution에는 다음 원칙을 포함한다.

- Spec Kit은 WHAT 담당
- Superpowers는 HOW 담당
- `/speckit.tasks` 필수
- `/speckit.implement` 사용 금지
- 테스트 통과 단위에서만 commit/push
- feature branch에서만 구현

## 브레인스토밍 후 commit 기준

채팅에서만 논의했다면 commit하지 않는다.  
브레인스토밍 결과를 파일로 저장했다면 commit한다.

```bash
git add .
git commit -m "docs: capture <feature-name> idea"
git push -u origin feature/<feature-name>
```

## 브랜치 마무리 전 확인

```bash
git status
npm test
npm run lint
npm run build
pytest
```

## Superpowers 마무리 프롬프트

```text
Superpowers finishing-a-development-branch를 사용해줘.
현재 브랜치의 테스트 상태, 남은 변경사항, merge/PR 가능 여부를 확인하고 마무리 절차를 제안해줘.
```

## merge 후 정리

```bash
git push
git checkout main
git pull
git branch -d feature/<feature-name>
```

원격 브랜치 삭제는 PR merge 후 필요할 때만 진행한다.

```bash
git push origin --delete feature/<feature-name>
```
