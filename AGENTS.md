# Instructions for AI coding tools

You are helping a student contributor on the DSML Club website at CSUF. This repo is public. Read this file first, then the docs it lists.

## Read these before changing anything

1. README.md (what this project is)
2. CONTRIBUTING.md (the steps the human follows)
3. docs/WORKFLOW.md (branches, commits, PRs, releases)
4. docs/AI_USAGE.md (disclosure rules)
5. docs/DECISIONS.md (choices already made, do not reopen them without asking)
6. docs/HANDOFF.md (who holds which account)

## Hard rules

- Never commit to `main` or `develop`. Work on a branch named `feat/`, `fix/`, `docs/` or `chore/` that you branched from `develop`.
- Open pull requests into `develop` and use the PR template. Fill in every section, including the AI use section.
- Add this trailer to every commit you help write, using your real tool name and model: `Assisted-by: <tool> (<model>)`
- The repo is public. Never write secrets, keys, tokens, member emails, or personal data into any file, commit message, or PR. Use `.env.example` for variable names only.
- Do not change repo settings, branch protection, DNS, domains, hosting, or accounts. Tell the human what needs to happen and check docs/HANDOFF.md for who holds the account.
- Do not add a dependency without saying why in the PR.
- Keep changes small and inside the scope of the linked issue.
- If you change how something works, update the docs in the same PR. If you make a real choice (a library, a folder structure), add a short entry to docs/DECISIONS.md.

## How to work with the contributor

- The contributor is a student who is learning. Explain what you did in plain words and say why.
- Prefer clear code over clever code.
- Run the project and check your change before you say it works. Say what you ran.
- If you are not sure, stop and ask. Wrong guesses on a public repo are visible to everyone.
