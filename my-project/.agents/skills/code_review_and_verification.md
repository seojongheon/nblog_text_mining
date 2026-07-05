# Skill — Code Review and Verification

## 사용 시점

기능 구현이 끝난 뒤 완료 선언 전에 사용한다.

## 목표

구현 결과가 `spec.md`, `plan.md`, `tasks.md`와 일치하는지 확인하고, 실제 테스트/빌드 결과를 기준으로 완료 여부를 판단한다.

## Code Review 요청 프롬프트

```text
Superpowers requesting-code-review를 사용해서 이번 feature branch를 리뷰해줘.
spec.md, plan.md, tasks.md와 실제 구현이 일치하는지 확인해줘.
Critical / High / Medium / Low로 나눠서 지적해줘.
```

## Review 기준

### Critical

- 데이터 손실 가능성
- 인증/권한 우회
- 결제/토큰 차감 오류
- API 키 노출
- 사용자가 남의 분석 결과를 볼 수 있음

### High

- 주요 기능 미구현
- 분석 결과 저장 누락
- 히스토리 재열람 불가
- 테스트 실패
- 빌드 실패

### Medium

- UX 흐름 불명확
- 오류 메시지 부족
- fallback 미흡
- 성능 저하 가능성

### Low

- 네이밍 개선
- 컴포넌트 분리
- 문서 보강
- 스타일 정리

## 리뷰 후 Git 원칙

리뷰만 받은 상태에서는 commit하지 않는다.  
수정 후 테스트가 통과하면 commit/push한다.

```bash
git add .
git commit -m "fix: address review findings for <feature-name>"
git push
```

## 최종 검증 프롬프트

```text
verification-before-completion을 사용해줘.
완료됐다고 주장하지 말고, 실제 테스트/빌드/수동 확인 결과를 기준으로 완료 여부를 판단해줘.
```

## 최종 검증 명령

```bash
git status
npm test
npm run lint
npm run build
pytest
```

수정사항이 없으면 commit하지 않는다.  
수정사항이 생기면 테스트 통과 후 commit/push한다.

## 브랜치 마무리 프롬프트

```text
Superpowers finishing-a-development-branch를 사용해줘.
현재 브랜치의 테스트 상태, 남은 변경사항, merge/PR 가능 여부를 확인하고 마무리 절차를 제안해줘.
```

## 브랜치 마무리 Git 예시

```bash
git push
git checkout main
git pull
git branch -d feature/<feature-name>
```
