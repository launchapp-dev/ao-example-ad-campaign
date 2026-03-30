# Ad Campaign Pipeline — Example Plan

## Overview

An end-to-end advertising campaign pipeline that takes a product/brand brief, researches target audiences, creates a creative strategy, generates copy variants with A/B test designs, produces image prompts, forecasts performance, allocates budget across channels, and outputs a launch-ready campaign package. Demonstrates AO as a **marketing operations system** — multiple specialized agents collaborate through structured handoffs, creative review loops, and data-driven decision-making.

---

## Agents

| Agent | Model | Role |
|---|---|---|
| **audience-researcher** | `claude-haiku-4-5` | Fast research agent — analyzes target demographics, competitor ads, market trends |
| **strategist** | `claude-opus-4-6` | Senior thinker — synthesizes research into creative brief and channel strategy |
| **copywriter** | `claude-sonnet-4-6` | Generates ad copy variants — headlines, body copy, CTAs for each channel and audience segment |
| **creative-director** | `claude-sonnet-4-6` | Reviews creative work, ensures brand consistency, verdicts: advance/rework |
| **media-planner** | `claude-sonnet-4-6` | Forecasts performance, allocates budget across channels, designs A/B test matrix |
| **launch-coordinator** | `claude-haiku-4-5` | Compiles final launch checklist, packages all deliverables, generates timeline |

**Models used:** 3 different models — Haiku for fast commodity work (research, packaging), Sonnet for creative and analytical work, Opus for high-level strategy.

---

## Phase Pipeline

```
1. audience-research    (agent)   — Research audience segments, competitors, trends
2. creative-brief       (agent)   — Synthesize strategy: positioning, messaging, channels
3. generate-copy        (agent)   — Write copy variants for each channel × segment
4. creative-review      (agent)   — Review all creative for quality, brand fit, impact
                                    Decision: advance | rework
   on_verdict:
     rework → generate-copy (with feedback, max 3 attempts)
5. media-plan           (agent)   — Budget allocation, A/B test design, performance forecasts
6. compile-package      (command) — Assemble all outputs into campaign package
7. launch-checklist     (agent)   — Final QA, timeline, launch readiness assessment
```

### Key Routing

- **Creative review loop** — creative-director can send copy back to copywriter up to 3 times with specific feedback
- **Strategy informs everything** — strategist's brief is read by all downstream agents
- **Media planning after creative** — budget allocation considers the approved creative variants
- **Command phase for packaging** — deterministic assembly of all deliverables into a structured output

---

## Workflows

### `run-campaign` (default)
Full pipeline: research → brief → copy → review → media → package → checklist

### `quick-brief`
Strategy only: research → brief (useful for testing positioning before committing to full creative)

---

## Schedule

```yaml
campaign-monday:
  cron: "0 10 * * 1"           # Weekly Monday 10 AM — new campaign cycle
  workflow_ref: run-campaign
  description: "Weekly campaign generation cycle"
```

---

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Read/write all campaign files — briefs, copy, media plans, deliverables |
| **sequential-thinking** | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for strategy development and budget optimization |

---

## Supporting Files

```
examples/ad-campaign/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   ├── schedules.yaml
│   └── mcp-servers.yaml
├── config/
│   ├── brand-guidelines.yaml     # Brand voice, visual identity, do's and don'ts
│   ├── channel-specs.yaml        # Ad specs per channel (character limits, image sizes, formats)
│   └── budget-params.yaml        # Total budget, channel min/max allocations, CPM benchmarks
├── templates/
│   ├── creative-brief-template.md    # Template for strategist's creative brief
│   └── media-plan-template.md        # Template for media planner's output
├── sample-input/
│   └── product-brief.yaml        # Sample product/brand input for demo runs
├── output/                       # All generated deliverables
│   ├── audience-report.md        # From audience-researcher
│   ├── creative-brief.md         # From strategist
│   ├── copy-variants.yaml        # From copywriter (structured per channel × segment)
│   ├── review-feedback.md        # From creative-director (on rework)
│   ├── image-prompts.md          # From copywriter (AI image generation prompts)
│   ├── media-plan.yaml           # From media-planner (budget allocation, forecasts)
│   ├── ab-test-matrix.yaml       # From media-planner (test design)
│   ├── campaign-package/         # From compile-package command
│   │   ├── README.md
│   │   ├── creative-assets.yaml
│   │   └── launch-brief.md
│   └── launch-checklist.md       # From launch-coordinator
├── scripts/
│   └── compile-package.sh        # Assembles final campaign package from outputs
├── PLAN.md
├── CLAUDE.md
└── README.md
```

---

## Phase Details

### 1. audience-research (agent: audience-researcher)
- **Input:** `sample-input/product-brief.yaml`
- **Action:** Research target audience demographics, psychographics, competitor ad strategies, trending messaging in the vertical
- **Output:** `output/audience-report.md` — audience personas, competitor landscape, messaging opportunities, channel preferences

### 2. creative-brief (agent: strategist)
- **Input:** `output/audience-report.md`, `config/brand-guidelines.yaml`
- **Action:** Synthesize research into actionable creative strategy — positioning statement, key messages per segment, channel selection, tone direction
- **Output:** `output/creative-brief.md` — complete creative brief following `templates/creative-brief-template.md`

### 3. generate-copy (agent: copywriter)
- **Input:** `output/creative-brief.md`, `config/channel-specs.yaml`, `config/brand-guidelines.yaml`
- **Action:** Generate copy variants for each channel × audience segment combination. Include headlines, body copy, CTAs, and image generation prompts.
- **Output:** `output/copy-variants.yaml` (structured YAML), `output/image-prompts.md`

### 4. creative-review (agent: creative-director) — DECISION CONTRACT
- **Input:** `output/copy-variants.yaml`, `output/creative-brief.md`, `config/brand-guidelines.yaml`
- **Action:** Review all creative for brand consistency, messaging impact, channel fit, and A/B testability
- **Verdict:** `advance` (creative approved) or `rework` (with feedback in `output/review-feedback.md`)
- **Decision contract:** `{ verdict: "advance" | "rework", reasoning: string }`
- **Max 3 rework attempts** before auto-advancing

### 5. media-plan (agent: media-planner)
- **Input:** `output/copy-variants.yaml`, `output/audience-report.md`, `config/budget-params.yaml`
- **Action:** Allocate budget across channels based on audience overlap and expected performance. Design A/B test matrix. Forecast impressions, clicks, conversions per variant.
- **Output:** `output/media-plan.yaml`, `output/ab-test-matrix.yaml`

### 6. compile-package (command)
- **Program:** `bash scripts/compile-package.sh`
- **Action:** Gather all outputs into `output/campaign-package/` with a structured README
- **Timeout:** 60 seconds

### 7. launch-checklist (agent: launch-coordinator)
- **Input:** All outputs in `output/campaign-package/`
- **Action:** Generate timeline, QA checklist, launch day runsheet, post-launch monitoring plan
- **Output:** `output/launch-checklist.md`

---

## AO Features Demonstrated

1. **Multi-agent pipeline** — 6 agents with distinct specialized roles across the campaign lifecycle
2. **Phase routing / rework loop** — Creative director sends copy back to copywriter on quality issues
3. **Decision contracts** — Creative review uses structured advance/rework verdicts
4. **Multi-model routing** — Haiku for research and packaging, Sonnet for creative and analytical work, Opus for strategy
5. **Output contracts** — Structured YAML outputs for copy variants, media plans, and A/B test matrices
6. **Command phases** — Shell script for deterministic package assembly
7. **Scheduled workflows** — Weekly campaign generation cycle via cron
8. **MCP servers** — filesystem for all file I/O, sequential-thinking for strategy reasoning
9. **Multiple workflows** — Full campaign run vs quick brief-only mode

---

## Design Decisions

- **No real ad platform APIs** — This is a demo. The pipeline generates campaign plans and creative assets as files. The README explains where you'd plug in Google Ads API, Meta Marketing API, etc.
- **Opus only for strategy** — The most expensive model handles the highest-leverage decision (positioning and messaging strategy). Creative execution uses Sonnet.
- **Structured copy output** — Copy variants are YAML, not free-form markdown, so they could be programmatically loaded into ad platforms.
- **Channel-agnostic design** — `config/channel-specs.yaml` defines channel constraints so the same pipeline works for Google, Meta, LinkedIn, TikTok, etc.
- **Sequential creative → media** — Media planning happens after creative approval so budget allocation accounts for the actual creative variants that will run.

---

## README Outline

1. One-liner: "AI-powered ad campaign pipeline — from audience research to launch-ready creative package"
2. Workflow diagram (ASCII showing phase flow with creative review loop)
3. Quick start: `cd examples/ad-campaign && ao daemon start`
4. Agent roster table
5. How the creative review loop works
6. Campaign output walkthrough
7. Configuration (brand guidelines, channel specs, budget params)
8. AO features demonstrated
9. Extending with real ad platforms (Google Ads, Meta, LinkedIn)
10. Requirements (no API keys needed — runs as a planning/creative tool)
