# essential_skills

A production-readiness standard for every app, website or system I build. 449 rules in 13 categories, each with **why**, **how**, and **how to check**, so it works both while building and as a pre-launch audit.

Categories: reliability · security · cost control · legal · app store · AI-agent shortcuts · visual design · UX · motion · accessibility & i18n · performance & ops · baseline features · design references.

Severity: **P0** blocks launch · **P1** fix before/just after launch · **P2** polish · **Taste** optional style.

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/abdulsalamhassan/essential_skills.git ~/.claude/skills/essentials-repo
ln -s ~/.claude/skills/essentials-repo/essentials ~/.claude/skills/essentials
```

**Claude Code (one project)**: copy `essentials/` into `.claude/skills/`.

**Claude.ai / Claude app**: zip the `essentials/` folder and upload it under Settings → Capabilities → Skills.

**Other agents (Cursor, Codex, Gemini CLI)**: add to `AGENTS.md` / rules:
```
Before building or launching, follow essentials/SKILL.md and the relevant files in essentials/references/.
```

## Use
- "Run essentials on this app" → audit report (template in `essentials/AUDIT-TEMPLATE.md`)
- Building a screen, form or API → the skill applies the matching rules automatically
- "Add this to essentials: …" → new rule in the standard format, logged in `essentials/CHANGELOG.md`

## Update everywhere
```bash
cd ~/.claude/skills/essentials-repo && git pull
```
