# Claude Skills

Shared [Claude Code](https://code.claude.com) skills, packaged as a plugin marketplace so every project and session gets the same skills from one place.

## Install

In Claude Code:

```
/plugin marketplace add DBBARUAH/Skills
/plugin install core-skills@dbbaruah-skills
/plugin install instagram@dbbaruah-skills
```

Update later with `/plugin marketplace update dbbaruah-skills`.

## Skills

| Skill | Use it when |
|---|---|
| `feature-value-check` | Deciding whether a feature is worth building |
| `mock-to-real-data` | Replacing mocks/localStorage with a typed model + API |
| `ship-change` | Committing, pushing, or opening a PR |
| `instagram` (plugin `instagram`) | Instagram Graph API: profile, posts, insights, publishing, DMs |
| `instagram-analysis` (plugin `instagram`) | Analysing account performance into a content plan |

## Adding a skill

1. Create `plugins/<plugin>/skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Make the `description` specific — it decides when Claude uses the skill.
3. Bump `version` in that plugin's `.claude-plugin/plugin.json`.

**What belongs here:** skills useful across projects. Project-specific skills stay in that project's `.claude/skills/`.

Never put secrets or credentials in skill files.
