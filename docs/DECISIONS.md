# Decisions

A short log of choices we made and why. Add a new entry at the bottom when you make a real choice (a library, a folder structure, a hosting change). Do not rewrite old entries. If a choice changes, add a new entry that says so.

Entry format: date, what we decided, why, and anything we are not sure about.

---

## 2026-12-05: The repo is public

**Decision:** The code lives in a public repository under the `csuf-dsml` GitHub organization.

**Why:** The club wants this project to be visible proof of student work. Public history (issues, PRs, reviews) lets recruiters and future members see how it was built.

**Consequence:** Nothing secret can ever be committed. Secrets live in hosting settings. See CONTRIBUTING.md.

## 2026-12-05: Two long-lived branches, pull requests only

**Decision:** `main` is the live site and `develop` is the integration branch. Work happens on short feature branches. Both long-lived branches are protected and need a pull request with 1 approval.

**Why:** It keeps the live site safe and gives every change a reviewer and a written description.

**Details:** docs/WORKFLOW.md.

## 2026-12-05: AI is allowed, with disclosure

**Decision:** Contributors may use AI tools. They must disclose it in the PR and with an `Assisted-by` commit trailer.

**Why:** AI is a normal part of building software now. Hiding it hurts trust and makes review harder. Disclosing it is cheap.

**Details:** docs/AI_USAGE.md.

## 2026-12-05: Domain and email are owned by the club, not a person

**Decision:** The domain titandsml.com and the club accounts are held under the club Gmail. Recovery goes to two people.

**Why:** The previous site, Discord, and email each depended on one person who then left. We do not want that again.

**Details:** docs/HANDOFF.md.

## 2026-12-05: No database until a feature needs one

**Decision:** Start with a simple site. Add Supabase only when a feature needs stored data, such as datathon registration.

**Why:** A database adds security work and moving parts. The launch pages do not need it.

## Open question: hosting

**Status:** Not decided.

**Context:** The plan is Vercel. The free Hobby plan is for personal, non-commercial use, and it may not deploy cleanly from an organization repository or for commits by other people. Test a deploy before building much on it. If it does not work, the options are a paid Vercel plan or another host.

**Next step:** A maintainer makes a test deploy and records the result here.
