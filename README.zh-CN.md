# brand-analysis

面向 AI Agent 的品牌分析：一边是品类经济，一边是品牌诊断。

[English](README.md) | 简体中文

同组另外两个 skill：[market-analysis](https://github.com/nyctocereusnicola/market-analysis) · [competitor-analysis](https://github.com/nyctocereusnicola/competitor-analysis)

适用于 WorkBuddy、Claude Code、Codex，以及任何遵循 [Agent Skills](https://agentskills.io) 规范的 agent。

## 回答什么

两个问题，一个裁决。

1. **品类**：这里能不能赚到钱？利润在哪个价格带、被谁拿走、还剩多少、是增量还是存量。
2. **品牌**：它站在哪、靠什么守住、能不能从这里赢。

报告开头一行就是答案：

> [品牌] 在 [市场] 的 [品类] 里处于 [价格带]。利润主要来自 [环节]。它最强的资产是 [...]，最大的风险是 [...]，可以站的位置是 [...]。

## 三种模式

| 模式 | 适用 | 产出 |
|---|---|---|
| **A — 品牌诊断** | 「分析一下这个品牌」「品牌体检」 | 品类层、品牌层、可站的位置 |
| **B — 品类评估** | 「这个品类值不值得做」「帮我选品」 | 品类层 + 选品 5 筛 |
| **C — 新品牌** | 「我要在这个品类做一个新品牌」 | 品类层、空位、1–3 个定位选项 |

## 品类层

六个维度，每个只问一句。

| 维度 | 问题 |
|---|---|
| **C1** 规模与渗透率 | 占大类多少？渗透率到顶了吗？增量还是存量？ |
| **C2** 价格带与利润 | 各价位谁在买？毛利落在价值链的哪一段？ |
| **C3** 竞争集中度 | 谁定义了这个品类？谁掌握货架？ |
| **C4** 消费者选择 | 在品牌之间怎么挑？为什么换？ |
| **C5** 供给 | 做不做得出来？成本压不压得住？ |
| **C6** 生命周期 | 在上升，还是在被替代？ |

## 品牌层

八个维度，每项对照品类打 1–5 分。

| 维度 | 看什么 |
|---|---|
| **B1** 品牌资产 | share of search、社媒体量、品牌联想 |
| **B2** 定位 | 定位陈述、参照系、差异点与共同点、证据、触点一致性 |
| **B3** 产品与价格架构 | SKU 矩阵、价格阶梯、hero SKU、对品类价格带的覆盖 |
| **B4** 渠道 | 渠道结构、货架与平台可见度、渠道毛利与话语权 |
| **B5** 内容与增长 | 内容柱、发布节奏、爆款率、投放角度、达人层级、搜索 |
| **B6** 口碑 | 评分、好评主题、差评主题、未满足需求 |
| **B7** 视觉识别 | logo、包装、一致性、货架识别度、价格感（只描述，不改稿） |
| **B8** 单位经济 | 价格、贡献毛利、CAC、LTV、回本、价格弹性 |

**裁决**：品类可行、品牌强 —— 可做，守住。品类可行、品牌弱 —— 可做，但换个位置。品类不行、品牌强 —— 把品牌挪到别的品类。两边都不行 —— 不做。

**选品 5 筛（模式 B）**：需求已验证且在增长；复购周期稳定；存在没被满足的细分需求；本地竞争未形成垄断；单位经济跑得通。中 4 条及以上为优先，3 条先验证，2 条及以下放弃。

## 报告里有什么

- 先写边界：`本次分析的 [品类] 包含……，不包含……`。边界不定，不同来源能差几倍。
- 价格带用销量占比和销售额占比衡量，不列竞品价格清单。
- 每个数字标注 `[确认]`、`[推断]`、`[不确定]` 或 `[数据缺口]`，附来源与日期。
- 每条建议落到四件事：价格带、人群、渠道、差异点。「加强品牌建设」不算建议。
- 每份报告都写明：什么情况会证明它错了。
- 声量、销量、利润分开看。赢了流量、输了毛利，不算赢。

## 什么时候用

- 「分析一下这个品牌」「品牌诊断」「品牌体检」
- 「这个品类怎么样」「看一下价格带和利润结构」
- 「帮我选品」
- English: "analyse brand X", "brand diagnosis", "how is this category doing"

## 目录

```
brand-analysis/
├── SKILL.md                主流程：定范围（模式 A/B/C）→ 品类层 → 品牌层 → 裁决
└── references/
    ├── category-layer.md   品类六维：指标、公式、四象限、利润池、判定
    ├── brand-layer.md      品牌八维：审计问题、1–5 评分锚点
    └── report-template.md  模式 A / B / C 的报告骨架
```

## 安装

把 `brand-analysis/` 文件夹拷进你的 agent 的 skills 目录：

| Agent | 全局（用户级） | 单项目 |
|---|---|---|
| **WorkBuddy** | `~/.workbuddy/skills/` | `.workbuddy/skills/` |
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` |
| **Codex / 其他 Agent Skills agent** | 见对应 agent 文档 | 同上 |

重载 skill，然后用自然语言说需求，或直接 `/brand-analysis`。

### 可选数据层

只有 Markdown，不含 API key，也不需要：用内置网页搜索就能跑。涉及社媒证据时会引用配套 skill（`agent-reach`、`scrapecreators-api`、`competitor-social-research`、`ad-library-teardown`、`comment-mining`），需另行安装。缺哪个都照常运行，标 `[数据缺口]`，不猜。

## 输出语言

skill 指令用中文写，技术术语保留英文，与作者日常工作方式一致。报告可以中文交付，也可以英文为主、中文对照交付客户。

## 致谢

方法改编自三个 MIT 开源 skill 库：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)、[ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills)、[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)。详见 [CREDITS.md](CREDITS.md)。

## 许可

[MIT](LICENSE) © 2026 nyctocereusnicola
