# GCP Architecture Diagram — Wiki

Documentation and development notes for the [gcp-architecture-diagram](https://github.com/MisterTK/gcp-architecture-diagram) skill.

## What This Is

A skill for AI agents that generates professional, pixel-perfect GCP architecture diagrams as SVG. The agent writes a declarative JSON spec describing the architecture; a bundled Python renderer produces the output with 45 official Google Cloud icons. No external dependencies.

## Development Sessions

| Date | Topic |
|------|-------|
| [2026-04-06](2026-04-06-Plugin-Distribution-and-Claude-Desktop-Support) | Plugin distribution restructure, Claude Desktop ZIP install, multi-platform support |

## Install Methods

| Platform | Method |
|----------|--------|
| Claude Desktop | [⬇ Download ZIP](https://github.com/MisterTK/gcp-architecture-diagram/releases/download/latest/gcp-architecture-diagram.zip) → Customize → Skills → Add Skill |
| Claude Code | `claude plugin add MisterTK/gcp-architecture-diagram` |
| Skills CLI (any agent) | `npx skills add MisterTK/gcp-architecture-diagram` |
| Google ADK | `SkillToolset(skill_dir="skills/gcp-architecture-diagram")` |
| Manual | `git clone` into `.claude/plugins/` |
