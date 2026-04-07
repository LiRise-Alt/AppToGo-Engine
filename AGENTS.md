# Agent Instructions

When generating code, please follow the guidelines and rules defined for this project.

---

## Git

All commits go directly on `main`. This is a single-developer repo — never create feature branches or open PRs unless explicitly instructed.

---

## GitHub Operations

All **GitHub-related** actions **must** follow `.agents/docs/GITHUB.md` (CLI usage, multi-account handling, credential selection).

**At a glance:** prefer **[GitHub CLI](https://cli.github.com/) (`gh`)** for all GitHub tasks. Pick the active account per `GITHUB.md`:

1. Check `git config --local credential.username`
2. Verify it exists in `gh auth status`
3. Switch with `gh auth switch --user <login>` if needed
4. Then proceed with the `gh` command

Never use `user.name` as the GitHub username — it is a display name, not an account handle.

---

## Notification on Completion

After **any skill or multi-step mission** finishes, always invoke the **bingbong** skill (`.agents/skills/bingbong/SKILL.md`) to play an audible notification so the user knows the task is done.