<div align="center">
  <a href="https://www.kynetiqlabs.com">
    <img src="https://www.kynetiqlabs.com/icon-48.png" width="44" height="44" alt="Kynetiq Labs" />
  </a>
  <h1>Memora</h1>
  <p>
    <strong>The founder's persistent memory layer built on Claude and plain-text Obsidian vaults.</strong>
  </p>
  <p>
    Institutional memory that loads before you type, compounds across every venture, and runs 27 founder playbooks from local Markdown files you own.
  </p>
  <p>
    <a href="#architecture">Architecture</a>
    &nbsp;&middot;&nbsp;
    <a href="#vault-layout">Vault Layout</a>
    &nbsp;&middot;&nbsp;
    <a href="#playbooks">Playbooks</a>
    &nbsp;&middot;&nbsp;
    <a href="#setup">Quickstart</a>
    &nbsp;&middot;&nbsp;
    <a href="https://www.kynetiqlabs.com">Kynetiq Labs</a>
  </p>
</div>

---

## Why Memora Exists

Founders spend hours re-briefing teammates, advisors, investors, and AI assistants on context that already exists in their heads. Every cold chat starts from zero. Every closed session loses the rationale behind decisions, GTM positioning, and competitive signals.

**Memora** replaces ephemeral chat history with a structured, plain-text knowledge vault that Claude reads before answering. Decisions, market intelligence, and operating playbooks live in Markdown files under your control and grow sharper every week.

```mermaid
flowchart LR
  A["Raw Signals & Calls<br/>(Inputs)"] --> B["Capture & Synthesis<br/>(prompts/05-capture-signal.md)"]
  B --> C["Persistent Vault<br/>(CLAUDE.md + Venture Graph)"]
  C --> D["Execution Playbooks<br/>(27 Domain Workflows)"]
  D --> E["Deliverables<br/>(Outputs & Feedback)"]
  E --> C
  C --> F["7:00 AM Brief<br/>(prompts/04-morning-intel.md)"]
```

---

## Architecture

Unlike vector-store RAG over unorganized notes, Memora maintains a pre-reasoned, cross-linked Markdown graph:

1. **Identity Layer (`templates/CLAUDE.md`):** Generated once from a 9-question interview (`prompts/01-founder-profile.md`), encoding company stage, ICP, GTM motion, north star metric, active bets, and competitors so every session opens with full context.
2. **Venture Pipelines (`prompts/02-build-venture.md`):** Each initiative follows a four-stage directory flow (`Inputs` -> `Process` -> `Outputs` -> `Feedback`) so raw notes never pollute finished deliverables or outcome logs.
3. **Composable Playbooks (`prompts/03-build-playbook.md`):** Turns any repeated founder workflow into a single-phrase command backed by live vault evidence.
4. **Autonomous Maintenance (`prompts/04-morning-intel.md`):** Scheduled daily synthesis that files overnight captures, flags stale links, and prepares a three-line morning brief.

---

## Vault Layout

```text
memora/
├── LICENSE
├── README.md
├── templates/
│   └── CLAUDE.md                        # Founder profile loaded automatically on every session
├── prompts/
│   ├── 01-founder-profile.md            # 9-question onboarding interview -> writes CLAUDE.md
│   ├── 02-build-venture.md              # Spins up Inputs / Process / Outputs / Feedback per bet
│   ├── 03-build-playbook.md             # Converts any repeated workflow into a repeatable playbook
│   ├── 04-morning-intel.md              # Daily 7:00 AM filing, link check, and 3-line brief
│   └── 05-capture-signal.md             # Ingests calls, links, or notes and cross-links the vault
└── playbooks/
    ├── sales/                           # pipeline-review, deal-autopsy, cold-outreach, customer-expansion
    ├── fundraising/                     # investor-research, monthly-investor-update, data-room-checklist, term-sheet-compare
    ├── hiring/                          # job-description, interview-scorecard, onboarding-brief, reference-check-prep
    ├── product/                         # prd-from-calls, feature-prioritization, release-notes, competitor-feature-gap
    ├── content/                         # linkedin-from-insight, founder-newsletter, case-study, content-calendar
    ├── strategy/                        # weekly-debrief, quarterly-planning, advisor-brief, partnership-eval, board-pack
    └── intelligence/                    # industry-signal, regulatory-watch
```

---

## Playbooks

27 domain-specific playbooks organized across seven core founder functions:

| Domain | Included Playbooks | Primary Output |
| :--- | :--- | :--- |
| **Sales** | `pipeline-review`, `deal-autopsy`, `cold-outreach`, `customer-expansion` | Deal health audits, loss post-mortems, tailored outreach |
| **Fundraising** | `investor-research`, `monthly-investor-update`, `data-room-checklist`, `term-sheet-compare` | Investor briefs, metric updates, diligence gap checks |
| **Hiring** | `job-description`, `interview-scorecard`, `onboarding-brief`, `reference-check-prep` | Anchored scorecards, 30-day onboarding context |
| **Product** | `prd-from-calls`, `feature-prioritization`, `release-notes`, `competitor-feature-gap` | Discovery-backed PRDs, ICP scoring, release comms |
| **Content** | `linkedin-from-insight`, `founder-newsletter`, `case-study`, `content-calendar` | Insight-grounded posts, newsletters, customer stories |
| **Strategy** | `weekly-debrief`, `quarterly-planning`, `advisor-brief`, `partnership-eval`, `board-pack` | Friday pattern detection, board decks, partner evals |
| **Intelligence** | `industry-signal`, `regulatory-watch` | Filtered market briefings and impact action plans |

---

## What Changes in Practice

| Without Memora | With Memora |
| :--- | :--- |
| Re-briefing Claude at the start of every chat | `CLAUDE.md` loads your entire company context automatically |
| Rebuilding board packs and investor updates from scattered tabs | One-phrase playbooks synthesize real metrics from the last 30 days |
| Competitor research rotting in static slide decks | Living competitive pages cross-linked to positioning and ICP docs |
| Weeks spent onboarding new hires | Instant role-specific briefs grounded in real ICP and objection logs |
| Skipped weekly reviews | 500-word Friday debrief surfacing slipped metrics and repeated blockers |

### Compounding Horizon

| Horizon | Vault Depth |
| :--- | :--- |
| **Month 1** | Founder profile, active bets, venture directories, baseline playbooks |
| **Month 3** | Dated decision history, detailed ICP objections, live competitor tracking |
| **Month 6** | Multi-quarter pattern detection, instant onboarding, compounding institutional memory |

---

## Setup

### 1. Prerequisites

- **Claude Desktop** (`claude.com/download`) with the **Code** tab enabled
- **Obsidian** (`obsidian.md`) with a new local vault named `memora`

### 2. Connect Obsidian via Local REST API

In Obsidian: **Settings -> Community plugins -> Turn on community plugins -> Browse -> Local REST API -> Install -> Enable**, then copy your API key.

**HTTP / HTTPS MCP (recommended):**

```bash
claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp/ --header "Authorization: Bearer YOUR-API-KEY"
```

If local self-signed HTTPS prompts a certificate warning, use HTTP on port `27123`:

```bash
claude mcp add --transport http obsidian http://127.0.0.1:27123/mcp/ --header "Authorization: Bearer YOUR-API-KEY"
```

**Fallback stdio MCP (`uvx`):**

```bash
claude mcp add-json obsidian-vault '{ "command": "uvx", "args": ["mcp-obsidian"], "env": { "OBSIDIAN_API_KEY": "YOUR-API-KEY", "OBSIDIAN_HOST": "127.0.0.1", "OBSIDIAN_PORT": "27124" } }'
```

Verify the connection in Claude Code by asking it to list files in your Obsidian vault.

### 3. Initialize Your Vault

1. **Founder Profile:** Run the prompt in `prompts/01-founder-profile.md` to generate `CLAUDE.md` at your vault root.
2. **First Venture:** Run `prompts/02-build-venture.md` to create an `Inputs / Process / Outputs / Feedback` folder for an active initiative.
3. **Custom Playbooks:** Use `prompts/03-build-playbook.md` to capture recurring tasks into reusable commands.
4. **Daily 7:00 AM Schedule (Optional):** In Claude Desktop (**Schedule -> + New task -> Daily 7:00 AM**), wire `prompts/04-morning-intel.md`.
5. **External Read-Only Context (Optional):** Connect Calendar, Gmail, or Notion MCP servers with read-only permissions.

---

## Security Boundary

Do not rely on prompt instructions alone to protect sensitive files. Connecting an agent to a vault grants file read/write access.

- Back up the vault to a **private** Git repository for full version history.
- Scope external MCP integrations to **read-only** wherever possible.
- Never store API keys, credentials, or secrets inside vault Markdown files.

---

## Contributing

Contributions to playbooks, prompt templates, and vault workflows are welcome:

- Keep templates model-agnostic and free of hardcoded vault paths or secrets.
- Open a pull request against `main` describing the workflow or prompt improvement.

---

## Acknowledgments & License

Inspired by Andrej Karpathy's LLM Wiki concept, adapted into a structured founder operating system with profile schemas, venture pipelines, domain playbooks, and daily synthesis.

MIT License. Copyright (c) 2026 [Kynetiq Labs](https://www.kynetiqlabs.com).
