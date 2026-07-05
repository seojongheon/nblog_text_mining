# Token Efficiency Rules for AI Coding Projects

This document defines general rules for reducing unnecessary context usage when an AI coding agent analyzes and modifies a project. It is written without depending on any specific service or domain so it can be reused in future projects.

## 1. Limit Context Scope

- For each task request, specify the goal, the files to read, and the files not to read.
- The agent should not start by reading all project files that are unrelated to the task.
- Unless the change is large, do not automatically read root-level documents, all migrations, all type files, or lockfiles.
- For a specific bug fix, first inspect only the related components, server actions, APIs, data access code, and test files.

## 2. Files and Folders to Exclude

Exclude the following items from the AI agent's default search and analysis scope.

- `node_modules`
- `.next`
- `dist`
- `build`
- `coverage`
- `.turbo`
- `.vercel`
- `.git`
- `package-lock.json`
- `pnpm-lock.yaml`
- `yarn.lock`
- images, videos, and binary assets
- `.env`
- `.env.local`
- `.env.*`
- temporary folders and cache folders

Read lockfiles only when investigating dependency conflicts or installation issues.

## 3. Split Long Prompts

- Do not put planning, UI, database, security, testing, and deployment requirements into a single prompt.
- For large projects, split requests into the following stages.
  - Requirements organization
  - Database design
  - UI implementation
  - Feature implementation
  - QA
  - Security review
  - Deployment preparation
- Save the results of each previous stage as documentation, and reference only the necessary documents in the next task.

## 4. Manage Rule Documents

- Keep only one short `AGENTS.md` or `RULES.md` file at the project root.
- Move detailed rules under `docs/agent`.
- Keep the root rule file within 80 to 120 lines when possible.
- Link to detailed documents, and do not require the agent to read every detailed document for every task.
- Remove outdated project names, example domains, and unused technology stacks from rule documents.

## 5. Split Large Files

- Treat a single source file as a candidate for splitting once it starts exceeding 300 lines.
- Treat files over 700 lines as high-priority split candidates.
- Treat files over 1,000 lines as structures that significantly reduce task accuracy and token efficiency.
- Do not place UI, state management, forms, sheets/dialogs, server calls, and utility functions all in one file.
- Separate page views, shared components, form components, state hooks, and server actions.

## 6. Distinguish Generated Files from Source Files

- Read automatically generated type files only when necessary.
- Read migration SQL only for database work or RLS work.
- Check design images and Figma materials only for UI work.
- Check deployment documents only for deployment tasks.
- Check security documents only for security reviews.

## 7. Documentation Rules

- Store long original specifications in `docs/specs`.
- Keep summaries that the AI should read repeatedly in a separate, short `docs/agent/summary.md` file.
- Do not keep accumulating feature-specific decisions in one document; split them by topic.
- Do not mix completed one-off task instructions into operational rule documents.

## 8. Request Template

Use the following format first when requesting work from the AI.

```text
Task goal:
- 

Files to read:
- 

Files not to read:
- node_modules
- .next
- package-lock.json
- design images
- all rule documents

Modification scope:
- 

Verification method:
- 
```

## 9. Agent Work Principles

- First use `rg` or a limited `find` to locate only relevant files.
- Always apply exclusions to file listing commands.
- For long files, use `rg -n` to find related functions and lines before reading the entire file.
- For bug fixes that do not require large-scale refactoring, read only around the related functions.
- In the final response, briefly list the main files read and the files modified.

## 10. New Project Startup Rules

- Do not ask the agent to implement all requirements at once from the beginning.
- Save the full specification as documentation, and limit the first implementation request to the MVP scope.
- Split AI rule documents into a short summary and a detailed version.
- Early in the project, configure `node_modules`, build outputs, and environment variable files to be excluded from both search scope and Git.
