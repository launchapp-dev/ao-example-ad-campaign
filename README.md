# Ad Campaign Pipeline

AI-powered ad campaign pipeline — from audience research to launch-ready creative package.

## What It Does

This pipeline takes a product brief and autonomously produces a complete advertising campaign:
audience personas, competitive analysis, creative strategy, ad copy for every channel and
segment, image generation prompts, A/B test designs, budget allocation, and a launch checklist.

A creative review loop ensures quality — the creative director agent sends copy back to the
copywriter (up to 3 times) before approving it for production.

---

## Workflow Diagram

```
sample-input/product-brief.yaml
         │
         ▼
┌─────────────────────┐
│  1. audience-research│  ← audience-researcher (Haiku)
│     Personas, comps, │
│     channel mapping  │
└─────────┬───────────┘
          │ output/audience-report.md
          ▼
┌─────────────────────┐
│  2. creative-brief  │  ← strategist (Opus)
│     Positioning,    │
│     key messages,   │
│     channel strategy│
└─────────┬───────────┘
          │ output/creative-brief.md
          ▼
┌─────────────────────┐  ◄──────────────────────────┐
│  3. generate-copy   │  ← copywriter (Sonnet)       │
│     Copy variants   │                              │
│     Image prompts   │                           (rework, max 3x)
└─────────┬───────────┘                              │
          │ output/copy-variants.yaml                │
          ▼                                          │
┌─────────────────────┐    rework verdict            │
│  4. creative-review │  ──────────────────────────►─┘
│     Brand & strategy│  ← creative-director (Sonnet)
│     quality review  │
└─────────┬───────────┘
          │ advance verdict
          ▼
┌─────────────────────┐
│  5. media-plan      │  ← media-planner (Sonnet)
│     Budget alloc    │
│     A/B test matrix │
│     Perf forecasts  │
└─────────┬───────────┘
          │ output/media-plan.yaml
          ▼
┌─────────────────────┐
│  6. compile-package │  ← bash script (command phase)
│     Assembles all   │
│     deliverables    │
└─────────┬───────────┘
          │ output/campaign-package/
          ▼
┌─────────────────────┐
│  7. launch-checklist│  ← launch-coordinator (Haiku)
│     Timeline, QA,   │
│     launch runsheet │
└─────────┬───────────┘
          │
          ▼
    output/launch-checklist.md
```

---

## Quick Start

```bash
cd examples/ad-campaign
ao daemon start

# Run the full campaign pipeline
ao queue enqueue \
  --title "novabrew-spring-2026" \
  --description "Spring acquisition campaign for NovaBrew coffee subscription" \
  --workflow-ref run-campaign

# Or run strategy only (no creative production)
ao queue enqueue \
  --title "novabrew-positioning-test" \
  --description "Quick positioning brief before committing to full creative" \
  --workflow-ref quick-brief

# Watch it run
ao daemon stream --pretty
```

Edit `sample-input/product-brief.yaml` to run campaigns for different products or brands.

---

## Agents

| Agent | Model | Role |
|-------|-------|------|
| **audience-researcher** | claude-haiku-4-5 | Researches audience personas, competitor ads, channel preferences |
| **strategist** | claude-opus-4-6 | Synthesizes research into positioning and creative brief |
| **copywriter** | claude-sonnet-4-6 | Generates all ad copy variants and image prompts per channel × segment |
| **creative-director** | claude-sonnet-4-6 | Reviews creative quality and brand alignment — verdicts advance or rework |
| **media-planner** | claude-sonnet-4-6 | Allocates budget, designs A/B tests, forecasts performance |
| **launch-coordinator** | claude-haiku-4-5 | Compiles launch checklist, timeline, and day-of runsheet |

**3 models in use:** Haiku for fast commodity work (research, packaging), Sonnet for
creative and analytical work, Opus for the highest-leverage strategic decisions.

---

## The Creative Review Loop

The creative director can send copy back to the copywriter up to 3 times:

```
copywriter → creative-director
                    │
        ┌──────────┴──────────┐
        │ advance             │ rework
        │                     │
        ▼                     ▼
    media-plan      generate-copy (with feedback)
                     (max 3 attempts, then auto-advance)
```

On rework, the creative director writes specific feedback to `output/review-feedback.md`,
which the copywriter reads on the next pass. After 3 rework attempts, the workflow advances
regardless — preventing infinite loops while maintaining quality intent.

---

## Campaign Output

After a successful run, `output/` contains:

| File | Contents |
|------|---------|
| `audience-report.md` | 3-5 audience personas, competitor analysis, messaging opportunities |
| `creative-brief.md` | Full strategic brief with positioning, key messages, channel strategy |
| `copy-variants.yaml` | All copy variants organized by channel → segment → variant |
| `image-prompts.md` | AI image generation prompts for DALL-E / Midjourney / Stable Diffusion |
| `review-feedback.md` | Creative director feedback (present if any rework occurred) |
| `media-plan.yaml` | Budget allocation, audience-channel mapping, performance forecasts |
| `ab-test-matrix.yaml` | A/B test hypotheses, variant pairs, metrics, sample sizes |
| `campaign-package/` | Assembled deliverable package with README and launch brief |
| `launch-checklist.md` | Pre-launch checklist, campaign timeline, launch day runsheet |

---

## Configuration

### Brand Guidelines (`config/brand-guidelines.yaml`)
Edit to match your brand — voice, tone, do's/don'ts, legal requirements, visual identity.

### Channel Specs (`config/channel-specs.yaml`)
Character limits and format requirements per channel. The copywriter checks these before
writing. Add or remove channels to control which platforms get creative.

### Budget Parameters (`config/budget-params.yaml`)
Total monthly budget, channel min/max allocation constraints, and industry CPM/CTR/CVR
benchmarks. The media planner uses these for allocation and forecasting.

---

## AO Features Demonstrated

1. **Multi-agent pipeline** — 6 specialized agents with distinct roles across the campaign lifecycle
2. **Phase routing / rework loop** — Creative director sends copy back to copywriter on quality issues
3. **Decision contracts** — Creative review phase uses `advance`/`rework` verdict with structured JSON output
4. **Multi-model routing** — Haiku for research/packaging, Sonnet for creative/analytical, Opus for strategy
5. **Command phases** — `compile-package.sh` is a deterministic shell script (no LLM needed)
6. **Scheduled workflows** — Weekly campaign cycle via `cron: "0 10 * * 1"` schedule
7. **Multiple workflows** — `run-campaign` (full) and `quick-brief` (strategy only)
8. **Output contracts** — Structured YAML outputs for copy variants and media plans
9. **MCP servers** — `filesystem` for all file I/O, `sequential-thinking` for strategy reasoning

---

## Requirements

No external API keys required — this pipeline generates campaign plans and creative assets
as files. Everything runs locally.

**Dependencies (auto-installed by npx):**
- `@modelcontextprotocol/server-filesystem`
- `@modelcontextprotocol/server-sequential-thinking`

---

## Extending with Real Ad Platforms

This is a planning and creative pipeline. To actually launch ads, you'd connect:

| Platform | API | What to build |
|---------|-----|---------------|
| Google Ads | Google Ads API | Upload campaigns from `media-plan.yaml`, create RSAs from `copy-variants.yaml` |
| Meta | Meta Marketing API | Create campaigns, ad sets, and ads from the structured outputs |
| LinkedIn | LinkedIn Marketing API | Upload Sponsored Content from copy variants |
| TikTok | TikTok for Business API | Create campaigns and ad groups |

Each integration would be a new MCP server (e.g., `mcp-google-ads`) added to `mcp-servers.yaml`
and used by a new `campaign-launcher` agent phase.

---

## Schedule

The `campaign-monday` schedule runs every Monday at 10 AM:

```yaml
cron: "0 10 * * 1"
workflow_ref: run-campaign
```

Edit `sample-input/product-brief.yaml` to control what campaign gets generated each week.
