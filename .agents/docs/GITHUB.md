# GitHub Operations

## Tool of choice: GitHub CLI (`gh`)

For all GitHub work—issues, PRs, releases, repo metadata, checks, and API calls—**prefer [GitHub CLI](https://cli.github.com/) (`gh`)** over raw `curl` to `api.github.com` or browser-only flows. Fall back to `curl` only when `gh` cannot perform the task.

Common entry points: `gh pr`, `gh issue`, `gh repo`, `gh run`, `gh release`, `gh api`, `gh auth`.

---

## Multi-account overview

`gh` can store multiple logins per host (GitHub.com and optional [GitHub Enterprise](https://docs.github.com/en/enterprise-server@latest/get-started/git-basics/about-github-and-git) hosts). Exactly one identity is active per host at a time unless overridden at invocation.

Use these commands to inspect the current state:

| Command | Purpose |
| ------- | ------- |
| `gh auth status` | List every `(host, login)` pair and which is active. |
| `gh auth switch --help` | Confirm available flags for this `gh` version. |

---

## Determining the preferred account

The preferred GitHub login for this repo is read from **this repository's local Git config**—never from the global `~/.gitconfig`—so the clone's intent is always explicit.

```bash
git config --local credential.username
```

If the value is set and non-empty, treat it as the **preferred `gh` login** for this repo. It is authoritative only when that username also appears in `gh auth status` for the target host (usually `github.com`). If it is absent, do not invent credentials—fall through to the next rule below.

> **Note:** Never use `user.name` as a GitHub username. It is a human-readable display name and may not match the account handle.

### Account selection order

1. **Access** — Prefer the login that has permission to reach the target repo, org, or resource. An incorrect account causes missing data or authentication errors.
2. **Project local config** — If `git config --local credential.username` is set and that login exists in `gh auth status` for the target host, use it.
3. **Fallback** — Use the currently active account shown in `gh auth status`, or run `gh auth switch` to select one, or ask the user.

---

## Account-selection procedure

**Always** run this check before issuing any `gh` command—including read-only ones:

1. Run `git config --local credential.username` to get the preferred login.
2. Run `gh auth status` to list logged-in accounts and identify the active one.
3. If the preferred login exists and is **not** currently active, run `gh auth switch --user <login>`.
4. Proceed with the intended `gh` command only after the correct account is confirmed.

Skip step 3 only when `credential.username` is unset, empty, or not found in `gh auth status`.

---

## Credentials and environment notes

**Git vs `gh`:** `git push`/`git pull` credentials and `gh`'s OAuth token are independent. After switching with `gh auth switch`, verify API identity with `gh auth status` before making API calls.

**Environment overrides:** `GH_TOKEN` and `GITHUB_TOKEN` override `gh`'s stored login for that invocation. If the wrong account is being used, check whether either variable is set in the environment.

**One-off host targeting:** Use `GH_HOST=github.com gh <command>` to pin a command to a specific host without switching the active account globally.

---

## Quick reference

| Topic | Rule |
| ----- | ---- |
| Preferred tool | Use `gh` for all GitHub operations. |
| Account inspection | `gh auth status` before every command. |
| Preferred login | `git config --local credential.username` → match against `gh auth status`. |
| Switching accounts | `gh auth switch --user <login>` when preferred login is not active. |
| One-off host | `GH_HOST=github.com gh <command>`. |
| Env overrides | Check `GH_TOKEN` / `GITHUB_TOKEN` if the wrong account is used. |
