# brand-analysis

Brand analysis for AI agents: category economics on one side, brand diagnosis on the other.

English | [简体中文](README.zh-CN.md)

Other skills in this set: [market-analysis](https://github.com/nyctocereusnicola/market-analysis) · [competitor-analysis](https://github.com/nyctocereusnicola/competitor-analysis)

Works with WorkBuddy, Claude Code, Codex and any agent that follows the [Agent Skills](https://agentskills.io) spec.

## What it answers

Two questions, one verdict.

1. **The category.** Can money be made here? Which price band holds the margin, who takes it, how much is left, and whether the game is growing or zero-sum.
2. **The brand.** Where does it stand, what protects it, and can it win from there.

The report opens with the answer in one line:

> [Brand] sits in [price band] in [category] in [market]. Profit comes mainly from [stage]. Its strongest asset is [...], its biggest risk is [...], and the position it can hold is [...].

## Three modes

| Mode | Used for | Output |
|---|---|---|
| **A — Brand diagnosis** | "analyse this brand", "brand audit" | Category layer, brand layer, positions the brand can hold |
| **B — Category check** | "is this category worth playing in", "help me pick a category" | Category layer plus a five-point selection screen |
| **C — New brand** | "I want to launch a brand in this category" | Category layer, open space, one to three positioning options |

## The category layer

Six dimensions. Each answers one question.

| Dimension | Question |
|---|---|
| **C1** Size and penetration | How much of the parent category is this, is penetration near its ceiling, and is the game growing or zero-sum? |
| **C2** Price bands and profit | Who buys each tier, and which stage of the value chain takes the margin? |
| **C3** Concentration | Who defines the category, and who controls the shelf? |
| **C4** Consumer choice | How do buyers choose between brands, and why do they switch? |
| **C5** Supply | Can it be made, and can cost be held? |
| **C6** Lifecycle | Is the category rising, or being replaced? |

## The brand layer

Eight dimensions, each scored 1–5 against the category.

| Dimension | Looks at |
|---|---|
| **B1** Brand equity | share of search, social presence, associations |
| **B2** Positioning | positioning statement, frame of reference, points of difference and parity, proof, consistency |
| **B3** Product and price architecture | SKU matrix, price ladder, hero SKU, coverage of the category's price bands |
| **B4** Channel | channel mix, shelf and platform visibility, channel margin and power |
| **B5** Content and growth engine | content pillars, cadence, outlier rate, ad angles, creator tiers, search |
| **B6** Customer voice | ratings, praise themes, complaint themes, unmet needs |
| **B7** Visual identity | logo, packaging, consistency, shelf recognition, price feel (observation only) |
| **B8** Unit economics | price, contribution margin, CAC, LTV, payback, price elasticity |

**Verdict.** Category viable and brand strong: play, and defend. Category viable and brand weak: play from a different position. Category weak and brand strong: move the brand to another category. Neither: walk away.

**Selection screen (Mode B).** Demand validated and growing; repurchase cycle stable; an unmet need in some sub-segment; no local monopoly; unit economics that work. Four or more: priority. Three: validate first. Two or fewer: drop.

## What goes into the report

- Boundaries first: "In this analysis, [category] includes ..., excludes ...". Without it, sources disagree by multiples.
- Price bands are measured by volume share and value share, not by listing rival prices.
- Every figure is tagged `[Confirmed]`, `[Inferred]`, `[Uncertain]` or `[Gap]`, with source and date.
- Every recommendation names four things: a price band, an audience, a channel and a point of difference. "Strengthen the brand" is not a recommendation.
- Each report states what would prove it wrong.
- Talk, sales and profit are kept apart: a brand that wins the feed and loses the margin is not winning.

## When to use it

- "Analyse brand X", "brand diagnosis", "brand health check"
- "How is this category doing?", "check the price band and profit structure"
- "Help me pick a category"
- 中文：「品牌分析」「品牌诊断」「品类分析」「这个品类怎么样」「价格带」「选品」

## Contents

```
brand-analysis/
├── SKILL.md                 workflow: scope (Mode A/B/C) → category layer → brand layer → verdict
└── references/
    ├── category-layer.md    the six dimensions: metrics, formulas, quadrant, profit pool, judgement
    ├── brand-layer.md       the eight dimensions: audit questions, 1–5 scoring anchors
    └── report-template.md   Mode A / B / C report skeletons
```

## Install

Copy the `brand-analysis/` folder into your agent's skills directory:

| Agent | User-wide | Per project |
|---|---|---|
| **WorkBuddy** | `~/.workbuddy/skills/` | `.workbuddy/skills/` |
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` |
| **Codex / other Agent Skills agents** | see your agent's docs | same pattern |

Reload the skills, then ask in plain language or call `/brand-analysis`.

### Optional data layer

Markdown only: no API keys, none needed. Built-in web search is enough to run. For social evidence it refers to companion skills (`agent-reach`, `scrapecreators-api`, `competitor-social-research`, `ad-library-teardown`, `comment-mining`), installed separately. If one is missing, the skill records a data gap instead of guessing.

## Output language

Skill instructions are written in Chinese with English technical terms, matching how the author works day to day. Reports can be delivered in Chinese, or in English with Chinese alongside for client use.

## Credits

Methods adapted from three MIT-licensed skill libraries: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills), [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach). Details in [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE) © 2026 nyctocereusnicola
