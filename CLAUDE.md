# Project Guidelines

## Language
- Follow the language rules defined in each project's own CLAUDE.md
- If no project-level language rule exists, respond in the same language as the user's prompt
- Code comments in English (industry standard)
- Commit messages in English (conventional commits)

## Code Style
- Use modern ES modules (import/export)
- Prefer TypeScript where possible
- Follow consistent naming conventions

## Workflow
- ALWAYS run tests after making code changes
- Commit with conventional commit messages (feat:, fix:, docs:, refactor:)
- Create PR for review, never push directly to main

## Git Conventions
- Branch naming: feature/xxx, bugfix/xxx, hotfix/xxx
- Keep commits atomic and well-described

## Context Management
- When context is long, use `/compact` to summarize before continuing
- When switching to a new session, create prompt summary in promptAI/PromptVx/
- See @promptAI/README.md for context transfer workflow

## IMPORTANT
- Always add error handling for async operations
- Never commit secrets or API keys
