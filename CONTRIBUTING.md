# Contributing

This is the start-here guide for anyone who writes code or docs for the DSML Club website. It is short on purpose. Read it once, then use it as a checklist.

## The 6 steps

1. **Pick or open an issue.** Every change starts as a GitHub Issue. No issue, no work. This is how we keep everything traceable.
2. **Branch from `develop`.** Never work directly on `main` or `develop`.

```
git checkout develop
git pull
git checkout -b feat/short-name
```

3. **Keep changes small.** One idea per branch. If it grows, split it into two.
4. **Commit with a clear message.** Format is in docs/WORKFLOW.md. If AI helped, add the `Assisted-by` line (see docs/AI_USAGE.md).
5. **Open a pull request into `develop`.** The form fills in on its own. Fill in every section. Link your issue with `Closes #12`.
6. **Get one approval, then merge.** If the reviewer asks for changes, push to the same branch. The PR updates itself.

Releases to the live site happen in a separate pull request from `develop` into `main`. A maintainer does that one.

## Branch names

`feat/...` for new things, `fix/...` for bug fixes, `docs/...` for docs only, `chore/...` for setup and cleanup.

## Rules that matter

- **This repo is public.** Never commit passwords, API keys, tokens, or personal info like member emails or phone numbers. Secrets go in the Vercel and Supabase settings. `.env.example` shows variable names only.
- **AI is allowed. Hiding it is not.** See docs/AI_USAGE.md.
- **Update the docs when you change how something works.**
- **Ask early.** If you are stuck for more than 30 minutes, post in the board Discord.

## Where things are

| File | What it is |
| --- | --- |
| README.md | What this project is and how to run it |
| CONTRIBUTING.md | This file |
| AGENTS.md | Instructions for AI coding tools (CLAUDE.md points to it) |
| docs/WORKFLOW.md | Branches, commits, reviews, releases |
| docs/AI_USAGE.md | How to use AI and how to disclose it |
| docs/DECISIONS.md | Choices we made and why |
| docs/HANDOFF.md | Accounts, hosting, and the yearly handoff checklist |
| .github/PULL_REQUEST_TEMPLATE.md | The PR form |

## Your first task

Your first pull request is the starting skeleton. Branch from `develop` (`feat/initial-skeleton`), add your files at the repo root, and do not delete or overwrite README.md. Add your setup and run steps into it instead. Open the PR into `develop`.
