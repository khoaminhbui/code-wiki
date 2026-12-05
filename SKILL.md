---
name: code-wiki
description: |
  Agent-maintained wiki where code is the source of truth. Captures decisions, rationale, and gotchas that code can't express. Zero infrastructure — flat markdown files. Works with Claude Code, Codex, Cursor, Gemini CLI.
---

# code-wiki

A wiki system for codebases where:
- **Code is the source of truth.** The wiki captures what code can't express — decisions, rationale, gotchas.
- **Agents draft it, humans audit.** The agent hypothesizes decisions and gotchas from code patterns. You confirm or correct — never write from scratch.
- **Zero infrastructure.** Flat markdown files. No vector DB, no indexing pipeline, no separate server.
- **Trigger-based freshness.** Topics re-verified only when relevant code changes (schema, API surface, refactors — trigger paths are set per stack by `/wiki-init`), not on every commit.

## installation

Install the whole package (`skills/` **and** `templates/` — `/wiki-init` reads `templates/conventions.md`). Paths below assume the layout stays intact: `<install-dir>/skills/*.md`, `<install-dir>/templates/*.md`.

### Claude Code

```bash
# option 1: clone into skills
git clone https://github.com/tuandm/code-wiki.git .claude/skills/code-wiki

# option 2: copy without git history
mkdir -p .claude/skills/code-wiki
cp -R /path/to/code-wiki/{SKILL.md,skills,templates,commands} .claude/skills/code-wiki/
```

Then install the ready-made command wrappers so `/wiki-init`, `/wiki-bootstrap`, `/wiki-lint` work as slash commands:

```bash
mkdir -p .claude/commands
cp .claude/skills/code-wiki/commands/*.md .claude/commands/
```

The wrappers point at `.claude/skills/code-wiki/skills/<command>.md`. If you install somewhere else, edit the path in each wrapper.

### Codex CLI

```bash
mkdir -p .agents/skills/code-wiki
cp -R /path/to/code-wiki/{skills,templates} .agents/skills/code-wiki/
```

Add to your `AGENTS.md`:
```markdown
## wiki skills
- Read `.agents/skills/code-wiki/skills/wiki-init.md` when asked to set up a wiki
- Read `.agents/skills/code-wiki/skills/wiki-bootstrap.md` when asked to bootstrap a wiki
- Read `.agents/skills/code-wiki/skills/wiki-lint.md` when asked to lint the wiki
```

### Cursor

```bash
mkdir -p .cursor/skills/code-wiki
cp -R /path/to/code-wiki/{skills,templates} .cursor/skills/code-wiki/
```

Add a rule file `.cursor/rules/code-wiki.md`:
```markdown
When the user asks about wiki, documentation, or tribal knowledge:
- For setup: read .cursor/skills/code-wiki/skills/wiki-init.md
- For bootstrapping: read .cursor/skills/code-wiki/skills/wiki-bootstrap.md
- For health checks: read .cursor/skills/code-wiki/skills/wiki-lint.md
```

### Gemini CLI

```bash
mkdir -p .gemini/skills/code-wiki
cp -R /path/to/code-wiki/{skills,templates} .gemini/skills/code-wiki/
```

Reference them in `GEMINI.md`:
```markdown
## wiki skills
- Wiki setup: read `.gemini/skills/code-wiki/skills/wiki-init.md`
- Wiki bootstrap: read `.gemini/skills/code-wiki/skills/wiki-bootstrap.md`
- Wiki lint: read `.gemini/skills/code-wiki/skills/wiki-lint.md`
```

### Any other agent

The skills are plain markdown instruction files. Any agent that can read files and follow instructions can use them. Point your agent at the skill file and tell it to execute the steps.

## commands

| Command | What it does | Human effort |
|---|---|---|
| `/wiki-init` | Scaffold wiki/ in any project | ~2 min |
| `/wiki-bootstrap` | Agent scans code, drafts topics with hypothesized decisions, you audit | ~10 min |
| `/wiki-lint [--fix]` | Health audit with severity tiers | review |

## getting started

```
/wiki-init          # scaffold wiki/
/wiki-bootstrap     # agent scans code, drafts topics, you audit
```

That's it. ~15 minutes from zero to a working wiki.

## philosophy

Most LLM wiki tools either synthesize external sources (Karpathy pattern) or auto-generate from code (DeepWiki, Google Code Wiki). Neither captures **why** — the decisions, trade-offs, and gotchas that only humans know.

code-wiki fills the gap between what code shows and what engineers need to know. It uses a draft-first model: the agent scans your code, detects architectural shifts, complexity hotspots, and boundary layers, then hypothesizes decisions and gotchas with confidence scores. You audit the drafts — confirming, correcting, or skipping — instead of writing from scratch.

## keeping it fresh

Topics have `code-paths` in frontmatter. When your review workflow detects changes to the trigger paths `/wiki-init` chose for your stack (schema, API surface, handlers, queues) overlapping a topic's code-paths, the agent re-verifies that topic — re-reads the code, compares claims, updates what changed, stamps a new date.

`/wiki-lint` catches topics that slipped through triggers.

## works with

Claude Code, Codex CLI, Cursor, Gemini CLI — any agent that can read markdown files.
