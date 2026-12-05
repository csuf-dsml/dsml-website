# AI use policy

Short version: use AI if it helps you. Tell us when you do. You are responsible for every line you submit.

## Why we ask you to disclose

This repo is public and it is part of what members show to recruiters. Honest disclosure makes reviews faster, because reviewers know what to double check, and it keeps the project credible.

## The rules

1. **Disclose in two places.** Fill in the "AI use" section of the pull request, and add an `Assisted-by` trailer to each commit AI helped with.
2. **Understand it before you submit it.** If you cannot explain a change in review, do not submit it. Ask the AI to explain it or to make it simpler.
3. **Check everything.** AI makes confident mistakes: packages that do not exist, outdated APIs, insecure defaults. Run the code and test it.
4. **No secrets and no private data in prompts.** Do not paste keys, `.env` files, member emails, or anything from the database into an AI tool.
5. **AI does not touch shared accounts.** AI tools must not deploy, change DNS, change repo settings, or log in to club accounts. A person does those.

## What counts as using AI

Anything beyond spellcheck: generated code, rewritten code, generated docs, or an explanation that changed what you wrote. Accepted autocomplete counts if it was more than a few words.

## The Assisted-by trailer

Add it as the last line of the commit message, after a blank line.

Format: `Assisted-by: <tool> (<model>)`

Examples:

```
Assisted-by: Claude Code (Sonnet 5.5)
Assisted-by: GitHub Copilot (GPT-5)
Assisted-by: Cursor (Claude Sonnet 5.5)
```

Use one line per tool. If you used no AI, add nothing. If your tool adds a `Co-Authored-By` line by itself, keep it, it is fine.

## The PR section

The pull request template has an "AI use" section. Check one box, then fill in the tool and model, what it helped with, and confirm you read and understand every line.

## If you use an AI coding tool

Point it at `AGENTS.md` first. It tells the tool how this repo works. `CLAUDE.md` already points Claude Code there.
