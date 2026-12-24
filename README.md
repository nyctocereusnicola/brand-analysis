# brand-analysis

**A two-layer brand skill for AI agents — category economics × brand diagnosis.**

English | [简体中文](README.zh-CN.md)

Part of a three-skill family: [market-analysis](https://github.com/nyctocereusnicola/market-analysis) · **brand-analysis** · [competitor-analysis](https://github.com/nyctocereusnicola/competitor-analysis)

Built for WorkBuddy / Claude Code / Codex and other agents that support the [Agent Skills](https://agentskills.io) spec.

---

## What it answers

Two questions, one verdict:

1. **Category layer** — can money be made in this category? Which price band holds the money, who takes it, how much is left, and is this an incremental or a zero-sum game.
2. **Brand layer** — where does this brand stand, what is its moat, and can it win?

> A brand analysis without the category layer is guesswork. A category analysis without the brand layer is an empty lecture.

Output starts with a one-sentence conclusion:

> "[Brand] sits at [price band + positioning] in [category] in [market]; the profit pool sits mainly at [stage]; its biggest strength is [ ]; its biggest risk is [ ]; the position it can own is [ ]."

## Three modes

| Mode | Trigger | Deliverable |
|---|---|---|
| **A — Brand diagnosis** | "analyse this brand", "brand audit", "how is this brand doing" | Category layer + brand layer + positions it can own |
| **B — Category opportunity / selection** | "is this category worth playing in", "help me pick a category" | Category 6 dimensions + the 5-screen selection check |
| **C — New brand positioning** | "I want to launch a brand in this category" | Category layer + white space + 1–3 positioning options |

---

## Category layer (6 dimensions)

| Dimension | Must answer |
|---|---|
| **C1** Size & penetration | How much of the parent category is this? Is penetration peaking? Incremental or zero-sum? |
| **C2** Price bands & profit structure | Who buys each tier? Which stage of the value chain takes the margin? |
| **C3** Category concentration | Who defines the category? Who controls the shelf? |
| **C4** Consumer choice logic | How do buyers choose between brands, and why do they switch? |
| **C5** Supply & supply chain | Can it be made? Can cost be controlled? |
| **C6** Lifecycle & trend signals | Rising, or being replaced? |

## Brand layer (8 dimensions, 1–5 score each)

| Dimension | What it looks at |
|---|---|
| **B1** Brand equity & awareness | share of search, social presence, associations |
| **B2** Positioning & differentiation | positioning statement, frame of reference, POD/POP, proof, consistency |
| **B3** Product & price architecture | SKU matrix, price ladder, hero SKU, band coverage vs category |
| **B4** Channel & distribution | channel mix, shelf visibility, channel margin and power |
| **B5** Content & growth engine | content pillars, cadence, outlier rate, ad angles, KOL tiers, search |
| **B6** Voice of customer | ratings, praise themes, complaint themes, unmet needs |
| **B7** Visual & identity | logo, packaging, consistency, shelf recognition, price-feel match (observation only) |
| **B8** Unit economics | price, contribution margin, CAC/LTV, payback, price elasticity |

**Verdict (2×2):** category viable × brand strong → play / defend · category viable × brand weak → play but reposition · category weak × brand strong → migrate the brand · both weak → walk away.

**Selection 5-screen (Mode B):** demand validated & growing · stable repurchase cycle · unmet niche need exists · local competition not yet monopolised · unit economics work. ≥4 yes → priority; 3 → observe/validate; ≤2 → drop.

---

## What makes it different

- **Category boundary is nailed down first.** "Our [category] = includes …, excludes …". Without it, sources disagree by multiples.
- **Price band distribution, not a competitor price list.** Volume share and value share per band, plus who takes profit at each stage.
- **Every number carries its receipt.** `[Confirmed]` / `[Inferred]` / `[Uncertain]` / `[Gap]` + source + date.
- **Volume of talk ≠ sales ≠ profit.** A brand winning the feed and losing the margin is not winning.
- **Every recommendation lands on four elements:** price band + audience + channel + differentiation point. No "strengthen brand building".
- **Counter-evidence is mandatory:** what would make this conclusion wrong, and which data is the killer assumption.

---

## When it triggers

- "analyse brand X", "brand diagnosis", "brand health check"
- "how is this category doing", "check the price band and profit structure"
- "help me pick a category" (选品)
- 中文：「品牌分析」「品牌诊断」「品类分析」「这个品类怎么样」「价格带 / 利润结构」「这个品牌能不能做起来」

---

## What's inside

```
brand-analysis/
├── SKILL.md                 workflow: lock scope (Mode A/B/C) → category layer → brand layer → synthesis → verdict
└── references/
    ├── category-layer.md    the 6 dimensions: metrics, formulas, quadrant, profit-pool chain, judgement
    ├── brand-layer.md       the 8 dimensions: audit questions, 1–5 scoring anchors, score table
    └── report-template.md   Mode A / B / C report skeletons
```

---

## Install

1. Copy the `brand-analysis/` folder into your agent's skills directory:

| Agent | User-wide | Per project |
|---|---|---|
| **WorkBuddy** | `~/.workbuddy/skills/` | `.workbuddy/skills/` |
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` |
| **Codex / other Agent Skills agents** | see your agent's docs | same pattern |

2. Reload skills. Ask in plain language, or call `/brand-analysis`.

### Optional data layer

Markdown only — **no API keys, no credentials**. Runs on built-in web search. For live social evidence it references optional companion skills (`agent-reach`, `scrapecreators-api`, plus `competitor-social-research`, `ad-library-teardown`, `comment-mining`). Missing companions never block a run: the skill records a data gap instead of guessing.

---

## Output & language

Skill instructions are written in Chinese with English technical terms (CAC, LTV, SKU, POD/POP…). Reports can be delivered in Chinese, or **English-first with Chinese alongside** for client-facing use.

---

## Credits

Methods adapted from three MIT-licensed open-source skill libraries: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills), [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach). See [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE) © 2026 nyctocereusnicola
