# RoR Audit Agent 🔍

A set of **Claude Code skills** that turn any Ruby on Rails codebase into a fully audited, documented, and improvement-ready project — in minutes.

Built by [Yondri Roa](https://www.upwork.com/freelancers/yondriroa) — Fractional CTO & AI Automation specialist.

---

## What it does

Drop these three skills into any Rails project and run them with Claude Code:

| Command | What it produces |
|---------|-----------------|
| `/audit` | Full codebase audit: security vulnerabilities, N+1 queries, missing indexes, code smells — prioritized by impact |
| `/document` | Auto-generated technical documentation: data models, API endpoints, services, integrations |
| `/suggest` | Prioritized architecture improvement suggestions with before/after code examples |

---

## Sample output

See what the agent produces on a real codebase:

- 📋 [Audit Report](sample-output/audit-report.md) — security issues, performance problems, health score
- 📖 [Documentation](sample-output/documentation.md) — complete technical docs generated from code
- 💡 [Improvement Suggestions](sample-output/suggestions.md) — refactors with code examples and effort estimates

---

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) installed (`npm install -g @anthropic-ai/claude-code`)
- A Ruby on Rails project (Rails 6+ recommended)
- Anthropic API key with credits

---

## Installation

```bash
# 1. Clone this repo into your Rails project root
git clone https://github.com/yondriroa/ror-audit-agent.git .claude-skills-tmp

# 2. Copy the skills and CLAUDE.md into your project
cp -r .claude-skills-tmp/.claude ./
cp .claude-skills-tmp/CLAUDE.md ./

# 3. Clean up
rm -rf .claude-skills-tmp
```

Or manually: copy the `.claude/` folder and `CLAUDE.md` into the root of your Rails project.

---

## Usage

Open Claude Code in your Rails project root:

```bash
cd your-rails-app
claude
```

Then run any of the three commands:

```
/audit .
```
```
/document .
```
```
/suggest .
```

You can also run them on a specific subdirectory:

```
/audit app/models
/document app/controllers
/suggest app/services
```

---

## How it works

Each skill is a markdown file in `.claude/skills/` that gives Claude Code a structured set of instructions for reading and analyzing your codebase. Claude Code reads your actual files — models, controllers, schema, routes, Gemfile — and produces output based on what it finds, not generic templates.

```
your-rails-app/
├── CLAUDE.md                    ← Agent context (expertise, output format)
├── .claude/
│   └── skills/
│       ├── audit/SKILL.md       → /audit command
│       ├── document/SKILL.md    → /document command
│       └── suggest/SKILL.md     → /suggest command
└── app/, config/, db/ ...       ← Your Rails app (unchanged)
```

---

## Customizing the agent

**Change the audit focus:**
Edit `.claude/skills/audit/SKILL.md` and add or remove sections. For example, to add a GraphQL API audit section:

```markdown
## Step 7 — GraphQL schema audit (if applicable)
Check `app/graphql/` for:
- Missing authentication on mutations
- N+1 risks without dataloader
- Overly permissive type permissions
```

**Adjust the output format:**
Edit `CLAUDE.md` to change how Claude structures its responses — add your company's severity labels, change the health score scale, or add custom sections.

---

## Use cases

- **Onboarding** — generate documentation for a legacy codebase a new developer needs to understand
- **Code review** — run `/audit` before a major release to catch issues
- **Technical debt sprints** — use `/suggest` to build a prioritized backlog of improvements
- **Client handoffs** — deliver professional audit reports alongside your work

---

## About

Built as a portfolio project to demonstrate practical Claude Code usage for Rails development workflows.

**Looking to automate your Rails codebase auditing or build custom AI agents for your development team?**
→ [Hire me on Upwork](https://www.upwork.com/freelancers/yondriroa)

---

## License

MIT — use freely, attribution appreciated.
