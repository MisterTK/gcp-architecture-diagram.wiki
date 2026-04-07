# 2026-04-06 — Plugin Distribution & Claude Desktop Support

## Overview

This session restructured the repository to work correctly as a Claude Code plugin, fixed path resolution in the skill instructions, and added a fully automated Claude Desktop install path via GitHub Actions-built ZIP.

---

## Problems Solved

### 1. Plugin install discovered no skills

The skill worked fine when cloned manually as a standalone skill (SKILL.md at the repo root), but when installed as a Claude Code plugin via `claude plugin add` or `/plugin install`, no skills were registered. The plugin system was running, but nothing appeared.

**Root cause:** The Claude Code plugin system looks for skills at `skills/<skill-name>/SKILL.md` inside the plugin directory. SKILL.md was sitting at the repo root — the right place for a standalone skill, wrong place for a plugin.

**Fix:** Moved SKILL.md and all supporting files (`assets/`, `scripts/`, `references/`) into `skills/gcp-architecture-diagram/`. The Skills CLI (`npx skills add`) gracefully falls back to searching the `skills/` subdirectory when no root SKILL.md exists, so both install methods work from the same structure.

Relevant files: `skills/gcp-architecture-diagram/SKILL.md`, `.claude-plugin/plugin.json`

---

### 2. Render command path was a non-functional placeholder

The SKILL.md workflow step told agents to run the renderer like this:

```
python <skill_dir>/scripts/render.py ...
```

`<skill_dir>` is just text — not a substitution variable. Agents had to infer the correct path from a hardcoded example (`/home/user/.claude/skills/...`) that wouldn't match their actual install location.

**Fix:** Replaced with `${CLAUDE_SKILL_DIR}`, the official Claude Code substitution variable that resolves to the directory containing the SKILL.md at runtime. Works correctly regardless of where the skill is installed.

---

### 3. No Claude Desktop install path

Claude Desktop supports uploading skills as ZIP files, but there was no packaged ZIP and no instructions for it.

**Why marketplace.json didn't work:** Adding `marketplace.json` to the repo and pointing it at itself (`"source": "."`) caused Claude Desktop's sync to hang indefinitely. A self-referential marketplace creates a processing loop — the client reads the manifest, tries to resolve the plugin from the same repo, finds the manifest again, and loops. This pattern is not supported.

**What worked instead:** A GitHub Actions workflow (`build-skill-zip.yml`) that runs on every push to `main`, zips the contents of `skills/gcp-architecture-diagram/`, and publishes it as an asset on a rolling `latest` pre-release tag. The ZIP URL is permanent and always current:

```
https://github.com/MisterTK/gcp-architecture-diagram/releases/download/latest/gcp-architecture-diagram.zip
```

This URL is hardcoded once in the README and never needs updating — the file behind it is always replaced by CI on each push.

---

### 4. Claude Desktop ZIP validation failures

Two separate issues caused "Plugin validation failed" on upload:

**Nested ZIP:** GitHub's artifact download (from the Actions tab) wraps files in an outer ZIP. Uploading that to Claude Desktop produced a ZIP containing a ZIP — rejected. Fix: CI publishes to a GitHub Release instead of an artifact. Release assets are served raw without wrapping.

**Quoted YAML description:** The SKILL.md description was wrapped in double quotes (`description: "..."`). Claude Desktop's validator rejected this even though it's valid YAML. Every official Anthropic skill example uses unquoted strings. Fix: removed the quotes.

---

## Final Repository Structure

```
gcp-architecture-diagram/
├── .claude-plugin/
│   ├── plugin.json          Claude Code plugin manifest
│   └── marketplace.json     Single-entry marketplace (for UI-based add flows)
├── .github/workflows/
│   └── build-skill-zip.yml  CI: builds ZIP, publishes to "latest" release
├── skills/
│   └── gcp-architecture-diagram/
│       ├── SKILL.md         Agent instructions, icon catalog, spec format
│       ├── assets/          gcp-icons.json (45 icons, ~80KB)
│       ├── scripts/         render.py, update_icons.py
│       └── references/      advanced-layouts.md
├── examples/                PNG screenshots
├── evals/                   5 test cases
└── README.md
```

---

## How Each Install Method Works

| Method | How it finds the skill |
|--------|----------------------|
| `claude plugin add` | Reads `.claude-plugin/plugin.json`, discovers `skills/gcp-architecture-diagram/SKILL.md` |
| `npx skills add` | No root SKILL.md → falls back to scanning `skills/` subdirectory |
| Claude Desktop ZIP | ZIP contains `gcp-architecture-diagram/SKILL.md` at root of archive |
| Google ADK | `SkillToolset` pointed directly at `skills/gcp-architecture-diagram/` |
| Manual git clone | Clone into `.claude/plugins/` — plugin structure auto-discovered |

---

## Key Lessons

- A repo can be both a Claude Code plugin (`plugin.json`) and a Skills CLI skill (no root SKILL.md needed — the CLI scans `skills/` as a fallback). These are compatible.
- `${CLAUDE_SKILL_DIR}` is the correct way to reference bundled assets in SKILL.md. Never use placeholder text like `<skill_dir>`.
- GitHub wiki repos cannot be initialized via API or git push — they require one manual page creation through the web UI.
- Self-referential `marketplace.json` (a repo listing itself as a plugin) causes sync hangs in Claude Desktop. Use a separate marketplace repo or submit to the official Anthropic marketplace instead.
- GitHub artifact downloads wrap files in an outer ZIP. Always publish to a Release for direct file downloads.
- Claude Desktop's SKILL.md validator requires unquoted YAML strings for the `description` field, despite quoted strings being valid YAML.
