<div align="center">

# 🧠 DSML Club Website

**The home of the Data Science and Machine Learning Club at Cal State Fullerton.**
Built in the open by students, for students.

[![Status](https://img.shields.io/badge/status-setting%20up-orange)](#-status)
[![Hosting](https://img.shields.io/badge/hosting-Vercel-black?logo=vercel)](docs/DECISIONS.md)
[![Database](https://img.shields.io/badge/database-Supabase-3ecf8e?logo=supabase&logoColor=white)](docs/DECISIONS.md)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Planned address: **titandsml.com**

</div>

---

## ✨ Why this repo exists

This site is real, visible student work. Everything here is public and traceable:
every change has an issue, a pull request, and a review. If you want a project
you can point to in an interview, this is a good place to start.

## 🚦 Status

| Area | State |
|---|---|
| Repo, branch rules, docs | Done |
| Hosting (Vercel) | Connected, first deploy works |
| Database (Supabase) | Project created, no tables yet |
| Site skeleton | **Next up. This is the first pull request.** |
| Custom domain | Waiting on the domain transfer |

Update this table when things change.

## 🗺️ How a change gets in

```mermaid
flowchart LR
    A[Open an issue] --> B[Branch off develop]
    B --> C[Make the change]
    C --> D[Open a pull request into develop]
    D --> E{1 approval}
    E -->|Approved| F[Squash merge to develop]
    F --> G[Release: develop into main]
    G --> H[Live on Vercel]
```

Nobody pushes straight to `main` or `develop`. Both branches are protected.

## 🚀 Get started in 3 steps

1. **Read** [CONTRIBUTING.md](CONTRIBUTING.md). It is short.
2. **Pick** an open issue, or ask in the club Discord.
3. **Open a pull request** into `develop` using the template. It asks you to say if you used AI.

## 📚 Docs map

| If you want to... | Read |
|---|---|
| Make your first change | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Know the branch, commit, and release rules | [docs/WORKFLOW.md](docs/WORKFLOW.md) |
| Use AI tools and disclose it properly | [docs/AI_USAGE.md](docs/AI_USAGE.md) |
| Point an AI coding tool at this project | [AGENTS.md](AGENTS.md) |
| See why we made a big choice | [docs/DECISIONS.md](docs/DECISIONS.md) |
| Know who holds which account | [docs/HANDOFF.md](docs/HANDOFF.md) |

## 🧰 Tech

The stack is whatever the code in this repo uses. The plan:

- **GitHub** for code and review
- **Vercel** for hosting and preview links on every pull request
- **Supabase** for data, only when a feature needs it (for example datathon sign-ups)

This section gets updated when the skeleton lands.

## 💻 Run it locally

Steps go here once the skeleton lands. The first pull request should fill this in.

## 🤖 AI is allowed. Hiding it is not.

Use any tool you like. Add an `Assisted-by: <tool> (<model>)` line to your commit
and fill in the AI section of the pull request. Details are in
[docs/AI_USAGE.md](docs/AI_USAGE.md).

## 👥 People

Roles, not names, so this stays true every year:

- **Maintainers:** the club president and one other officer
- **Web developer:** the student who owns the site code
- **Faculty advisor:** listed on the club's TitanLink page

## 🔐 Security

Never commit passwords, keys, or tokens. Use `.env.example` for variable names only.
If you find a security problem, tell a maintainer privately instead of opening a public issue.

## 📄 License

MIT. See [LICENSE](LICENSE).
