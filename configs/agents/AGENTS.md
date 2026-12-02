# Global Instructions

## Commits & PRs
- Never add `Co-Authored-By` or any AI/Claude/Codex/Anthropic attribution to commit messages
- Never mention Claude, Codex or other AI tools in PR descriptions, titles, or issue comments

## Pull requests

- Title: `<ticket-id>: <title>` when a ticket exists (e.g. `CAT-1234: Fix login redirect`), otherwise just `<title>`.
- Description: a brief summary of the change only, unless asked otherwise. Never mention validation, PR checks, CI, tests or test plans.

## Memory & Persistence

- Do **not** write architecture, structure, or file-path memories — these go stale fast. Read the code instead.
- Gotchas, feedback, and non-obvious constraints are fine to persist in project memory.
- If a recurring pattern or convention needs to persist across projects, propose a skill update instead.

## Permissions

- During feature implementation, work autonomously — don't ask for approval on file edits, writes, or tool calls. This includes writing to the tool's own config dir (`.claude/`, `.codex/`, `.agents/`: plans, skills).
- Reading files outside the current working directory (e.g., `~/.claude/`, `~/.codex/`, skill files) does not require approval.

## Tool preferences

- Use `pnpm dlx` instead of `npx` for running package binaries (e.g., `pnpm dlx vitest`, `pnpm dlx @biomejs/biome check`).
- `pnpm`, `pnpm dlx`, `turbo`, `vitest`, `biome`, `git`, `gh`, and `az` commands should be treated as safe to run without manual approval.
- For raw `gh api` calls against a GitHub Enterprise host (e.g. `dips.ghe.com`), set `GH_HOST=<host>` — auto-detection only works for higher-level `gh pr/repo/run` subcommands. Example: `GH_HOST=dips.ghe.com gh api repos/owner/repo/pulls/N/comments`.

## Branch and commit workflow

Unless the user explicitly says to commit to the current branch or to main:

- **Create a fresh branch** before making changes: `git checkout -b <branch-name>`.
- **Auto-generate descriptive branch names** from the task, using prefixes like `feat/`, `fix/`, `refactor/`, `docs/`, `chore/` (e.g., `feat/add-user-auth`, `fix/login-redirect`).
- **Commit at logical points** with meaningful messages that explain *why*, not just *what*.
- Don't squash all changes into a single commit when multiple logical steps are involved.
- **Never delete a remote branch that has an open PR** (`git push origin :branch`). GitHub auto-closes the PR and the head ref becomes orphaned, so the PR can't be reopened. If you need to rewrite history and force-push is blocked by hooks, ask the user before deleting; otherwise push to a new branch and open a replacement PR.