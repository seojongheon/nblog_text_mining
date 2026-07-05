# Wordcloud Project — Codex Rules & Skills

이 폴더는 워드클라우드 프로젝트에서 Codex 또는 AI 코딩 에이전트에게 적용할 Rule/Skill 문서 모음이다.

## 권장 배치

프로젝트 루트에 아래 구조 그대로 복사한다.

```txt
project-root/
  AGENTS.md
  .codex/
    rules/
      00_project_stack_and_boundaries.md
      01_spec_kit_superpowers_workflow.md
      02_git_commit_push_policy.md
      03_wordcloud_project_domain_rules.md
    skills/
      spec_kit_feature_workflow.md
      superpowers_tdd_implementation.md
      code_review_and_verification.md
      fastapi_supabase_wordcloud_analysis.md
      figma_ui_implementation.md
      branch_setup_and_finish.md
```

## 사용 방식

### 항상 적용할 문서

- `AGENTS.md`
- `.codex/rules/*`

### 특정 상황에서 사용할 문서

- 명세 작성: `spec_kit_feature_workflow.md`
- 구현 시작: `superpowers_tdd_implementation.md`
- 리뷰/검증: `code_review_and_verification.md`
- 분석 API 구현: `fastapi_supabase_wordcloud_analysis.md`
- Figma UI 구현: `figma_ui_implementation.md`
- 브랜치 시작/마무리: `branch_setup_and_finish.md`

## 가장 중요한 규칙

1. Spec Kit은 문서까지만 맡긴다.
2. Superpowers는 구현부터 맡긴다.
3. `/speckit.tasks`를 건너뛰지 않는다.
4. `/speckit.implement`와 Superpowers 구현을 동시에 쓰지 않는다.
5. 테스트가 통과한 단위에서만 commit/push한다.
