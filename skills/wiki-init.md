---
name: wiki-init
description: Scaffold a wiki/ directory in any project with index, conventions, log, and archive folder.
---

<objective>
Create the wiki infrastructure in the current project. One command, ~2 minutes, fully reversible.
</objective>

<process>

## Step 1: Detect project

- Identify the project root (look for `.git/`, `package.json`, `composer.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, `*.tf`, `terragrunt.hcl`, `serverless.yml`, `template.yaml`, etc.)
- Identify the primary language/framework, and whether the project is infrastructure-as-code or serverless (many projects are a mix — e.g. Python Lambdas deployed by Terraform)
- Check if a wiki/ directory already exists (if yes, ask user: reset or skip)
- Check if a docs/ or documentation/ directory exists (note for later bootstrap/scan)

## Step 2: Choose wiki location

Default: `documentation/wiki/` if `documentation/` exists, otherwise `wiki/` at project root.

Ask user to confirm or override.

## Step 3: Create scaffold

Create these files:

### `wiki/index.md`

```markdown
---
title: wiki index
last-updated: {today}
---

# wiki

Canonical reference docs for this project. One topic per file. The code is the source of truth; this wiki stores decisions, rationale, and current-behavior summaries that the code cannot express on its own.

## how to use

- Agents: load a topic file when the task touches code paths it describes.
- Humans: each topic is a 30-second read. Open the one you need.
- One file per topic, hard cap around 500 lines.

## topics

_Run `/wiki-bootstrap` to create initial topics from your codebase._

## see also

- [conventions.md](conventions.md) — format, triggers, creation rules
- [log.md](log.md) — operation log
```

### `wiki/conventions.md`

Use the template from `templates/conventions.md` (in the code-wiki install, next to this `skills/` folder). Fill in its re-verify trigger paths: `{migration-path}` = where the data schema changes, `{route-path}` / `{controller-path}` / `{resource-path}` = where the API surface and its handlers change. Start from the closest preset(s) below, combine several when the project mixes stacks:

| Stack | Schema / data changes | API surface / handlers |
|---|---|---|
| Laravel | `database/migrations/` | `routes/*.php`, `app/Http/Controllers/`, `app/Http/Resources/` |
| Rails | `db/migrate/`, `db/schema.rb` | `config/routes.rb`, `app/controllers/`, `app/serializers/` |
| Node/Express/NestJS | `migrations/`, `prisma/schema.prisma` | `routes/`, `controllers/`, `*.controller.ts` |
| Django | `*/migrations/`, `*/models.py` | `*/urls.py`, `*/views.py`, `*/serializers.py` |
| FastAPI / Flask | `alembic/versions/`, `models/` | router/blueprint modules, `schemas/` |
| Go | `migrations/`, `*.sql` | `handlers/`, router setup (`routes.go`, `server.go`) |
| Spring | `db/changelog/`, `db/migration/` (Liquibase/Flyway) | `*Controller.java`, `*Controller.kt` |
| Serverless (Lambda, Cloud Functions) | table/bucket definitions | handler entry modules, event-source definitions (queues, topics, streams, schedules) |
| Terraform / Terragrunt | `*dynamodb*.tf`, `*rds*.tf`, other data-store `.tf` | API gateway, queue, topic, IAM `.tf` files; per-env config (`env/*.hcl`, `*.tfvars`) |
| CDK / CloudFormation / SAM / Serverless Framework | table/bucket constructs | API, queue, function constructs; `template.yaml`, `serverless.yml` |

**Verify every path exists** before writing it (glob the repo). A trigger on a path that doesn't exist never fires and topics go stale silently.

If no preset fits, or most preset paths are missing: derive the paths from the scan — where does this project define its data schema, its external API, its message/event inputs? — and list them for the user to confirm. Never fall back to generic folder names that aren't in the repo.

Show the final trigger paths to the user as part of the Step 2 confirmation.

### `wiki/log.md`

```markdown
---
title: wiki operation log
last-updated: {today}
---

# wiki operation log

Append-only. Actions: created, updated, re-verified, archived, discovered, lint.

## log

{today} | created | wiki-infrastructure | initial scaffold via /wiki-init
```

### Archive folder

Create `change-logs/archive/` (or `wiki/archive/` if no change-logs directory exists) with a short readme.

## Step 4: Hook setup (optional)

Ask user: "Want a warn-only hook that flags dated files (yyyymmdd-*.md) being written to docs folders?"

If yes, create the hook script adapted to their agent platform:
- Claude Code: `.claude/hooks/` + `settings.json`
- Codex: `.agents/hooks/` or equivalent
- Other: provide the script, let them wire it

## Step 5: Report

Print what was created (including the trigger paths chosen) and suggest the next step: "Run `/wiki-bootstrap` to create initial topics from your codebase."

If existing docs were found (README, docs/, ADRs), mention that `/wiki-bootstrap` will read them as hints — but code stays the source of truth, and claims from docs that the code contradicts become gotchas ("README says X, code does Y"), not facts.

</process>
