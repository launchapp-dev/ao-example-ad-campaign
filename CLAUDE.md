# Ad Campaign Pipeline — Agent Context

## What This Project Does

This is an AI-powered advertising campaign pipeline. It takes a product brief and produces
a complete campaign: audience research, creative strategy, ad copy, image prompts, media plan,
A/B test matrix, and launch checklist.

## Project Layout

```
examples/ad-campaign/
├── .ao/workflows/
│   ├── agents.yaml          # 6 agents: researcher, strategist, copywriter, director, planner, coordinator
│   ├── phases.yaml          # 7 phases: research → brief → copy → review → media → package → checklist
│   ├── workflows.yaml       # run-campaign (full) and quick-brief (strategy only)
│   ├── mcp-servers.yaml     # filesystem + sequential-thinking
│   └── schedules.yaml       # Weekly Monday 10 AM schedule
├── config/
│   ├── brand-guidelines.yaml    # NovaBrew brand voice, do's/don'ts, visual identity
│   ├── channel-specs.yaml       # Character limits per channel (Google, Meta, LinkedIn, TikTok, YouTube)
│   └── budget-params.yaml       # Budget constraints, CPM/CTR benchmarks, LTV parameters
├── templates/
│   ├── creative-brief-template.md   # Structure for strategist's output
│   └── media-plan-template.md       # Structure for media planner's output
├── sample-input/
│   └── product-brief.yaml       # Input: NovaBrew coffee subscription demo brief
├── output/                      # All generated deliverables land here
│   └── campaign-package/        # Assembled package (from compile-package.sh)
├── scripts/
│   └── compile-package.sh       # Assembles output/ into campaign-package/
├── CLAUDE.md
└── README.md
```

## Workflow

```
audience-research → creative-brief → generate-copy → creative-review
                                                           │
                                      ┌────── rework ──────┘
                                      │   (max 3 attempts)
                                      └──► generate-copy
                                      advance ↓
                                      media-plan → compile-package → launch-checklist
```

## Agent Models

| Agent | Model | Why |
|-------|-------|-----|
| audience-researcher | claude-haiku-4-5 | Fast research, high-volume output |
| strategist | claude-opus-4-6 | Highest-stakes decision — positioning |
| copywriter | claude-sonnet-4-6 | Creative quality + channel spec compliance |
| creative-director | claude-sonnet-4-6 | Quality judgment + structured verdict |
| media-planner | claude-sonnet-4-6 | Analytical reasoning + structured output |
| launch-coordinator | claude-haiku-4-5 | Systematic checklist compilation |

## File Conventions

**Agents read from:**
- `sample-input/product-brief.yaml` — the product being advertised (audience-researcher)
- `config/brand-guidelines.yaml` — brand voice and rules (strategist, copywriter, creative-director)
- `config/channel-specs.yaml` — channel character limits (copywriter)
- `config/budget-params.yaml` — budget and benchmarks (media-planner)
- `templates/` — output structure templates (strategist, media-planner)

**Agents write to:**
- `output/audience-report.md` — audience personas and analysis
- `output/creative-brief.md` — strategic creative brief
- `output/copy-variants.yaml` — all ad copy (structured YAML)
- `output/image-prompts.md` — AI image generation prompts
- `output/review-feedback.md` — creative director feedback (rework only)
- `output/media-plan.yaml` — budget allocation and forecasts
- `output/ab-test-matrix.yaml` — A/B test designs

**Compile script produces:**
- `output/campaign-package/README.md`
- `output/campaign-package/launch-brief.md`
- `output/campaign-package/creative-assets.yaml`
- (copies of all output files)

## Key Design Decisions

- **No ad platform APIs** — this pipeline generates plans and creative as files. Actual
  campaign setup in Google/Meta/LinkedIn would be a separate integration layer.
- **Opus only for strategy** — the most expensive model is used only for positioning (the
  highest-leverage decision). All other agents use Sonnet or Haiku.
- **Structured YAML copy output** — copy-variants.yaml is machine-readable so it could be
  programmatically loaded into ad platforms or campaign management tools.
- **Command phase for packaging** — compile-package.sh is deterministic shell logic, not
  LLM reasoning. Command phases are faster and cheaper for deterministic tasks.
- **Sequential creative → media** — media planning happens after creative approval so budget
  allocation accounts for the actual creative variants that will run.

## Customizing for a Different Brand

1. Edit `sample-input/product-brief.yaml` with your product details
2. Edit `config/brand-guidelines.yaml` with your brand voice and rules
3. Edit `config/budget-params.yaml` with your budget and target KPIs
4. Run `ao queue enqueue --title "your-campaign-id" --workflow-ref run-campaign`

The channel specs in `config/channel-specs.yaml` are standard platform specs that rarely
change — you generally don't need to edit those.
