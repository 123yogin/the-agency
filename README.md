# The Agency

A modular Claude Code plugin suite spanning product design, full-stack engineering, DevOps, safety hooks, and a local 3D operations dashboard, built around least privilege and verified delivery.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Features

- **17 independent plugins (`63` agents, `74` skills, `5` commands, `3` hook suites, `42` MCP server definitions)**: Install only what a project needs through `.claude-plugin/marketplace.json`.
- **Product design and UI/UX rigor (`plugins/product-design`)**: Covers PRDs, brand discovery, design systems, UX research synthesis, WCAG 2.2 AA accessibility auditing (`accessibility-auditor`, `a11y-architect`), and a `ui-finish-gate` review that checks visual craft and missing UI states before sign-off.
- **Evidence-gated engineering and DevOps (`plugins/engineering`, `plugins/core-workflow`)**: Language-specific reviewers (`react-reviewer`, `typescript-reviewer`, `python-reviewer`, `go-reviewer`, `rust-reviewer`, `postgres-reviewer`), security auditors (`security-reviewer`, `ai-code-security-auditor`), infra/CI specialists (`terraform-reviewer`, `github-actions-hardener`, `deploy-verifier`, `sre`), and mobile/web implementers. Reviewers and auditors are read-only; implementers follow test-driven workflows and must verify output before reporting completion.
- **PreToolUse safety guards (`plugins/guards`)**: Intercepts `--no-verify` / `--no-gpg-sign` / `-n` commits (`block-no-verify.sh`), destructive commands like out-of-project `rm -rf`, force-pushes to `main`/`master`, `git reset --hard`, and `DROP TABLE` (`destructive-guard.js`), and weakening lint or TypeScript strictness configs (`config-protection.js`). Verified by 45 test cases in `plugins/guards/tests/run.sh`.
- **Agency HQ (`plugins/hq`)**: A local Node.js web dashboard (`127.0.0.1` by default, with optional LAN QR code access) featuring:
  - **Ask the Lead**: Read-only goal planning, editable task graphs, dependency-ordered `claude -p` execution, and explicit confirmation before file edits.
  - **Daily plan**: Scheduled read-only morning standup and evening report, isolated `daily/<date>-<slug>` git worktrees, task and USD spend caps, blocked deploy/push commands, and confirmation-gated PR creation.
  - **Office, Roster, Dispatch, and Health**: A Three.js r170 3D office driven by live transcripts (with a 2D mobile layout below 760px), searchable capability roster, review-before-run dispatch, and plugin/MCP health diagnostics.
  - **Built-in request security**: Per-launch action tokens, same-origin checks, DNS-rebinding `Host` validation, read-only access to `~/.claude`, and automatic secret redaction in logs and UI output. Verified by 72 tests in `plugins/hq/tests/*.test.mjs`.
- **Keyless and opt-in MCP integrations (`plugins/mcp-*`, `plugins/media`)**: 15 keyless servers on by default in `mcp-core` (Chrome DevTools, Playwright, Context7, `codebase-memory`, `ast-grep`, Repomix, read-only DBHub, mobile device control, MarkItDown, Excel, YouTube transcripts, Excalidraw, charts, `shadcn-ui`, Iconify icons), plus 8 opt-in integration packs (`mcp-git-hosting`, `mcp-cloud`, `mcp-data-ops`, `mcp-workspace`, `mcp-business`, `mcp-research`, `mcp-creative`, and the `media` RAW-to-web image pipeline).
- **Enforced repo standards (`CONVENTIONS.md`, `scripts/lint.mjs`)**: Automated validation of plugin manifests, trigger-scoped descriptions, tool permissions, and banned patterns across all plugins.

### Plugin Catalog

| Plugin | Purpose | Default |
|---|---|---|
| [`core-workflow`](plugins/core-workflow) | Brainstorming, planning, TDD, debugging, code review, `/commit`, `/pr`, and SessionStart bootstrap | Enabled |
| [`guards`](plugins/guards) | PreToolUse safety hooks for git, shell, SQL, and lint/TypeScript configs | Enabled |
| [`engineering`](plugins/engineering) | 27 review, implementation, debugging, mobile, deploy, and SRE agents | Enabled |
| [`product-design`](plugins/product-design) | PRDs, UX research, accessibility, design systems, brand discovery, and `ui-finish-gate` | Enabled |
| [`growth`](plugins/growth) | SEO, AEO, ASO, CRO, copywriting, pricing, launches, analytics, privacy, and legal drafts | Enabled |
| [`ai-data-docs`](plugins/ai-data-docs) | MCP builder, LLM evals, RAG, fine-tuning, SQL/stats analysis, and technical documentation | Enabled |
| [`meta`](plugins/meta) | Skill/agent authoring, decision council, context compaction, `/team-debug`, `/team-review` | Enabled |
| [`hq`](plugins/hq) | Agency HQ local server, 3D office, Ask the Lead, Daily plan, Dispatch, Roster, and Health (`/hq`) | Enabled |
| [`mcp-core`](plugins/mcp-core) | 15 keyless MCP servers for browser testing, docs, AST/graph search, SQL, diagrams, and UI | Enabled |
| [`mcp-git-hosting`](plugins/mcp-git-hosting) | GitHub and GitLab MCP servers | Opt-in |
| [`mcp-cloud`](plugins/mcp-cloud) | Read-only Supabase, Kubernetes, AWS, and Terraform MCP servers | Opt-in |
| [`mcp-data-ops`](plugins/mcp-data-ops) | Restricted-mode Postgres tuning and Grafana observability MCP servers | Opt-in |
| [`mcp-workspace`](plugins/mcp-workspace) | Notion, Google Workspace, and Slack MCP servers | Opt-in |
| [`mcp-business`](plugins/mcp-business) | Stripe, n8n, PostHog, and Google Analytics MCP servers | Opt-in |
| [`mcp-research`](plugins/mcp-research) | Tavily, Firecrawl, and SearXNG MCP servers | Opt-in |
| [`mcp-creative`](plugins/mcp-creative) | Penpot, ComfyUI, Blender, Figma, and fal MCP servers | Opt-in |
| [`media`](plugins/media) | Commercial-safe `raw-to-web` CLI workflow plus `image-optimizer`, `rembg`, and `comfyui` MCPs | Opt-in |

## Tech Stack

- **Runtime**: Node.js (`>=18` for `plugins/hq`; `>=20` recommended for `npx`-based MCP servers), ES Modules (`.mjs`) with zero external npm dependencies in `plugins/hq`.
- **Dashboard Frontend**: Vanilla HTML/CSS/ES Modules (`plugins/hq/runtime/public/`), vendored Three.js r170 (`plugins/hq/runtime/public/vendor/three/`), and vendored QR Code Generator (`plugins/hq/runtime/vendor/qrcodegen.mjs`).
- **Hooks & Scripts**: Bash (`session-start.sh`, `block-no-verify.sh`), Node.js (`destructive-guard.js`, `config-protection.js`, `scripts/lint.mjs`), and Python 3 stdlib scripts (`plugins/product-design`, `plugins/ai-data-docs`).
- **Python MCP Evaluation Harness** (`plugins/ai-data-docs/skills/mcp-builder/scripts/requirements.txt`): `anthropic>=0.39.0`, `mcp>=1.1.0,<2`.
- **MCP & External Tooling**: Claude Code plugin manifests (`.claude-plugin/marketplace.json`, `plugin.json`) and 9 `.mcp.json` configurations launching stdio/HTTP servers via `npx`, `uv` / `uvx`, `docker`, and HTTPS endpoints.
- **Testing**: Built-in Node test runner (`node --test`), Bash test harness (`plugins/guards/tests/run.sh`), and convention linter (`scripts/lint.mjs`).

## Architecture

```mermaid
flowchart LR
  User[Claude Code Session] --> Hooks[Hooks Layer]
  Hooks --> Start[core-workflow SessionStart]
  Hooks --> Guards[guards PreToolUse]
  User --> Catalog[17 Plugins in plugins/]
  Catalog --> Agents[63 Agents and 74 Skills]
  Catalog --> MCP[42 MCP Server Configs]
  Agents --> MCP
  User --> SlashHQ["/hq Command"]
  SlashHQ --> Launcher[hq.mjs Launcher]
  Launcher --> Server[server.mjs HTTP Server]
  Server --> App[app.mjs Router and Auth]
  App --> Lead[Lead and Daily Planner]
  App --> Dispatch[claude -p Dispatcher]
  App --> UI[Web UI and Three.js Office3D]
  App --> Transcripts[Read-only ~/.claude Logs]
  Lead --> Dispatch
  Dispatch --> Worktrees[Isolated Git Worktrees]
```

## Project Structure

```text
the-agency/
├── .claude-plugin/
│   └── marketplace.json       # Marketplace index of all 17 plugins
├── plugins/
│   ├── ai-data-docs/          # AI engineering, RAG, evals, SQL, docs
│   ├── core-workflow/         # Process skills, spec-reviewer, /commit, /pr, SessionStart hook
│   ├── engineering/           # 27 review, build, debug, mobile, deploy, and SRE agents
│   ├── growth/                # SEO, AEO, ASO, CRO, copy, analytics, and legal/privacy drafts
│   ├── guards/                # PreToolUse hooks and 45-case test suite
│   ├── hq/                    # Agency HQ server, web UI, Three.js office, and 72 tests
│   ├── mcp-business/          # Stripe, n8n, PostHog, Google Analytics MCP configs
│   ├── mcp-cloud/             # Read-only Supabase, Kubernetes, AWS, Terraform MCP configs
│   ├── mcp-core/              # 15 keyless MCP servers + read-only dbhub.toml
│   ├── mcp-creative/          # Penpot, ComfyUI, Blender, Figma, fal MCP configs
│   ├── mcp-data-ops/          # Restricted Postgres and Grafana MCP configs
│   ├── mcp-git-hosting/       # GitHub and GitLab MCP configs
│   ├── mcp-research/          # Tavily, Firecrawl, SearXNG MCP configs
│   ├── mcp-workspace/         # Notion, Google Workspace, Slack MCP configs
│   ├── media/                 # raw-to-web pipeline + image-optimizer, rembg, comfyui MCPs
│   ├── meta/                  # Skill/agent authoring, council, /team-debug, /team-review
│   └── product-design/        # PRDs, UX research, design systems, WCAG 2.2 AA, ui-finish-gate
├── scripts/
│   └── lint.mjs               # Zero-dependency convention and manifest validator
├── CONVENTIONS.md             # Authoring, permission, and quality standards
├── LICENSE                    # MIT License
└── NOTICE.md                  # Third-party attributions and licenses
```

## Run Locally

### Install as a Claude Code Marketplace

Prerequisites: Node.js 20+ (Node 18+ for HQ alone) and [uv](https://docs.astral.sh/uv/) for Python-based MCP servers. Some optional MCP servers require Docker or local apps (such as Penpot, ComfyUI, or Blender).

Inside Claude Code:

```text
/plugin marketplace add 123yogin/the-agency
/plugin install core-workflow@the-agency
/plugin install guards@the-agency
/plugin install engineering@the-agency
/plugin install product-design@the-agency
/plugin install mcp-core@the-agency
/plugin install hq@the-agency
```

Then start Agency HQ from Claude Code with `/hq` (or `/hq lan` for phone access on your local Wi-Fi).

### Run Agency HQ Standalone

```bash
node plugins/hq/runtime/bin/hq.mjs start --open
```

Other launcher subcommands: `status`, `stop`, `restart`, `url`, and flags `--lan`, `--port 8790`, `--open`.

### Run Tests and Validation

```bash
# Guard hooks test suite (45 cases)
bash plugins/guards/tests/run.sh

# Agency HQ unit and integration tests (72 tests)
node --test plugins/hq/tests/*.test.mjs

# Convention and manifest linter
node scripts/lint.mjs
```

If you have Claude Code installed, you can also validate the marketplace manifests with:

```bash
claude plugin validate .
```

### Environment Variables

No `.env.example` file is used in this repository. Opt-in MCP plugin keys are prompted by Claude Code on enablement and stored in your OS keychain (`user_config`), while runtime overrides can be set in your shell environment:

- **Agency HQ (`plugins/hq`)**:
  - `HQ_PORT=8790`
  - `HQ_BIND=127.0.0.1`
  - `HQ_TOKEN=your-token-here` (auto-generated by `hq.mjs`; only required if launching `plugins/hq/runtime/bin/server.mjs` directly)
  - `HQ_DATA_DIR=/path/to/hq-data`
  - `HQ_CLAUDE_BIN=claude`
  - `HQ_MAX_RUNS=4`
  - `HQ_ALLOWED_HOSTS=localhost`
  - `HQ_AUTOSTART=1`
  - `HQ_NO_SCHEDULE=1`
  - `HQ_MARKETPLACE=the-agency`
  - `CLAUDE_CONFIG_DIR=/path/to/.claude`
- **Guard hook overrides (`plugins/guards`)**:
  - `AGENCY_ALLOW_DESTRUCTIVE=1`
  - `AGENCY_ALLOW_CONFIG_EDIT=1`
- **Agent teams (`plugins/meta`)**:
  - `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
- **MCP servers and eval harness**:
  - `DATABASE_URL=postgresql://user:your-password-here@localhost:5432/dbname` (`mcp-core` read-only `dbhub`)
  - `AWS_REGION=us-east-1` (`mcp-cloud` `aws-api`)
  - `ANTHROPIC_API_KEY=your-key-here` (`ai-data-docs` `mcp-builder` evaluation script)
  - Opt-in MCP `user_config` keys (prompted by Claude Code when enabling those plugins): `github_token`, `gitlab_token`, `gitlab_api_url`, `postgres_uri`, `grafana_url`, `grafana_token`, `notion_token`, `google_oauth_client_id`, `google_oauth_client_secret`, `slack_token`, `n8n_api_url`, `n8n_api_key`, `posthog_api_key`, `ga_credentials_file`, `ga_project_id`, `firecrawl_api_key`, `searxng_url`, `figma_api_key`, `fal_key`.

## License

Licensed under the [MIT License](LICENSE). Third-party adaptations are credited in [NOTICE.md](NOTICE.md).

## Related Repositories

Material in this repository was reviewed and adapted from open-source collections including [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [wshobson/agents](https://github.com/wshobson/agents), [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), [obra/superpowers](https://github.com/obra/superpowers), [affaan-m/ECC](https://github.com/affaan-m/ECC), [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills), [anthropics/skills](https://github.com/anthropics/skills), [SuperClaude-Org/SuperClaude_Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework), and [humaedihume/kantor-agent](https://github.com/humaedihume/kantor-agent). See [NOTICE.md](NOTICE.md) and each plugin's `NOTICE.md` for exact file attributions and licenses.
