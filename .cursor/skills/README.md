# Cursor skills (Databricks AI Dev Kit)

These skills mirror the Claude skills in `.claude/skills/` so that Cursor has the same Databricks guidance and patterns.

- **Source:** `.claude/skills/` in this repo
- **Format:** Each skill is a folder with `SKILL.md` (YAML frontmatter + markdown) and optional reference files
- **Scope:** Project-level; available to anyone using this repository in Cursor

To refresh Cursor skills from Claude skills:

```bash
cp -R .claude/skills/* .cursor/skills/
```
