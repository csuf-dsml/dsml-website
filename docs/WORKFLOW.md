# Workflow

How code and docs move from an idea to the live site.

## Branches

| Branch | What it is | Who merges into it |
| --- | --- | --- |
| `main` | The live site. A merge here deploys to titandsml.com. | Maintainers only |
| `develop` | Where finished work collects. Gets a preview deploy. | Anyone with write access, after 1 approval |
| `feat/...` `fix/...` `docs/...` `chore/...` | One task each. Always branched from `develop`. | The author, after 1 approval |

`main` and `develop` are both protected. No direct pushes, no force pushes. Every change arrives through a pull request with at least 1 approval.

## Day to day

1. Pick or open an issue.
2. Branch from `develop`.
3. Make small commits.
4. Open a PR into `develop` and fill in the template.
5. A reviewer approves. You cannot approve your own PR.
6. **Squash and merge** the PR, then delete the branch.

## Releasing to the live site

When `develop` has something ready for the public:

1. Open a PR from `develop` into `main` titled `Release YYYY-MM-DD`.
2. List the PRs it includes in the description.
3. A maintainer approves it and uses **Create a merge commit**. Do not squash a release. Squashing makes `develop` and `main` drift apart and causes confusing conflicts.

## Commit messages

Format: `type: short summary` (under 72 characters). Types: `feat`, `fix`, `docs`, `chore`, `style`, `refactor`.

Reference the issue in the body. If AI helped, add the trailer at the end (details in docs/AI_USAGE.md).

```
feat: add board section to home page

Refs #12

Assisted-by: Claude Code (Sonnet 5.5)
```

## Reviews

A reviewer checks:

- Does it do what the issue says?
- Does it build, and does the preview look right?
- Any secrets or personal info in the diff?
- Are the docs updated if behavior changed?
- Is the AI section of the PR filled in honestly?

Try to review within 3 days. If you cannot, say so in the PR so someone else can.

## If something breaks on main

Use the Revert button on the merged release PR, then fix the problem on a normal branch. Do not push fixes straight to `main`.
