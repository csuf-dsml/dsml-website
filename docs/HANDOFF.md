# Handoff

This file explains who holds what, so the website survives when people graduate. **No passwords, keys, or personal emails go in this file.** This repo is public.

Private details (account emails, recovery contacts, renewal dates) live in the club's private Google Sheet "DSML Club Accounts & Access" in the club Drive. Ask the club president or the faculty advisor for access.

## What the site is

The public website for the DSML Club at CSUF, at titandsml.com. Built and maintained by student web developers. This repo is the source of truth.

## Who holds what (by role)

| Thing | Held by role | Backup role |
| --- | --- | --- |
| GitHub organization `csuf-dsml` | President | Second owner (see the private Sheet) |
| Domain titandsml.com (Namecheap) | Club account | President, advisor |
| Hosting (Vercel) | President | Web developer (member) |
| Database (Supabase), if added | President | Web developer (member) |
| Club Gmail | Club account | President, advisor |
| Discord, Instagram, TitanLink | President | Publicist, advisor |

Always keep two people who can recover each account.

## Start of a new web developer

1. Add them to the GitHub org and the web team (write access).
2. Have them read README.md, CONTRIBUTING.md, docs/WORKFLOW.md, and docs/AI_USAGE.md.
3. Give them one small starter issue.
4. Add them to the hosting team if the plan allows it.

## End of a web developer (before they leave)

1. Make sure everything they know is in the repo or in this folder of docs.
2. Merge or close their open PRs and branches.
3. Remove them from the GitHub team, hosting, and the database.
4. Rotate any keys or tokens they had access to.
5. Update the role list in the private Sheet.

## Yearly checklist (after officer elections)

- [ ] New president is an owner on the GitHub org, and the old one steps down to a member.
- [ ] Recovery contacts on the club Gmail and Namecheap are updated.
- [ ] Domain auto-renew is on and the payment method is valid.
- [ ] Advisor still has access to the club Gmail recovery.
- [ ] Branch protection is still on for `main` and `develop`.
- [ ] README.md and this file are up to date.
- [ ] Open question in docs/DECISIONS.md (hosting) is resolved or still tracked.
