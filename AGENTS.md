# Workspace Agent Rules

## Session Start
- Read `CONTEXT.md` before planning, editing code, or running commands.
- Respect all architecture decisions, build commands, and constraints listed in `CONTEXT.md`.

## Session Handoff
- When asked to wrap up, hand off, or prepare for switching IDEs, update `CONTEXT.md` with:
  1. New architectural decisions made this session.
  2. Completed tasks (with exact file paths modified).
  3. Remaining next steps and any open bugs or failing tests.
- Keep `CONTEXT.md` concise (under 150 lines) by summarizing older completed entries.

## Tool Routing (When n8n-agents MCP is Available)
- Use `docs_agent` for generating or updating READMEs, API specs, and technical documentation.
- Use `reviewer_agent` to audit significant architectural plans, Dockerfiles, CI/CD pipelines, or security-sensitive changes before final commit.
