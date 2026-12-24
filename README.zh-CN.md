# brand-analysis

**面向 AI Agent 的双层品牌分析 skill —— 品类经济 × 品牌诊断。**

[English](README.md) | 简体中文

三个 skill 家族之一：[market-analysis](https://github.com/nyctocereusnicola/market-analysis) · **brand-analysis** · [competitor-analysis](https://github.com/nyctocereusnicola/competitor-analysis)

适用于 WorkBuddy / Claude Code / Codex 以及其他支持 [Agent Skills](https://agentskills.io) 规范的 agent。

---

## 它回答什么

两个问题，一个裁决：

1. **品类层** —— 这个品类里能不能赚到钱？钱在哪个价格带、被谁拿走、还剩多少、是增量还是存量。
2. **品牌层** —— 这个品牌站在哪里、护城河是什么、能不能赢。

> 缺品类层的品牌分析是拍脑袋，缺品牌层的品类分析是空谈。

输出以一句话结论开头：

> 「[品牌] 在 [市场] 的 [品类] 中处于 [价格带 + 定位] 位置；利润池主要来自 [某环节]；最大优势是 [ ]，最大风险是 [ ]；可站的位置是 [ ]。」

## 三种模式

| 模式 | 触发 | 交付物 |
|---|---|---|
| **A — 品牌诊断** | 「分析一下这个品牌」「品牌体检」「这个品牌怎么样」 | 品类层 + 品牌层 + 可站位置 |
| **B — 品类机会 / 选品** | 「这个品类值不值得做」「帮我选品」 | 品类六维 + 选品 5 筛 |
| **C — 新品牌定位** | 「我要在这个品类做一个新品牌」 | 品类层 + 空位 + 1–3 个定位选项 |

---

## 品类层（六维）

| 维度 | 必须回答 |
|---|---|
| **C1** 规模与渗透率 | 品类占大类多少？渗透率到顶了吗？增量还是存量？ |
| **C2** 价格带与利润结构 | 各价位谁在买？利润落在价值链哪一环？ |
| **C3** 品类内竞争格局 | 谁定义了这个品类？渠道谁说了算？ |
| **C4** 消费者选择逻辑 | 消费者怎么挑？为什么换？ |
| **C5** 供给与供应链 | 做不做得出来？成本控不控得住？ |
| **C6** 生命周期与趋势信号 | 在上升，还是在被替代？ |

## 品牌层（八维，1–5 分）

| 维度 | 看什么 |
|---|---|
| **B1** 品牌资产与认知 | share of search、社媒体量、品牌联想 |
| **B2** 定位与差异化 | 定位陈述、参照系、POD/POP、证据、触点一致性 |
| **B3** 产品与价格架构 | SKU 矩阵、价格阶梯、hero SKU、对品类价格带的覆盖 |
| **B4** 渠道与分销 | 渠道结构、货架可见度、渠道利润与话语权 |
| **B5** 内容与增长引擎 | 内容柱、发布节奏、爆款率、投放角度、达人层级、搜索 |
| **B6** 口碑与真实评价 | 评分、好评主题、差评主题、未满足需求 |
| **B7** 视觉与识别 | logo、包装、一致性、货架识别度、价格感（只描述观察） |
| **B8** 单位经济 | 价格、贡献毛利、CAC/LTV、回本、价格弹性 |

**裁决（2×2）**：品类可行 × 品牌强 → 可做/守 · 品类可行 × 品牌弱 → 可做但换位置 · 品类不行 × 品牌强 → 换赛道 · 都不行 → 不做。

**选品 5 筛（模式 B）**：需求已验证且在增长 · 复购周期稳定 · 存在未被满足的细分需求 · 本地竞争尚未垄断 · 单位经济跑得通。≥4 条是 → 优先；3 条 → 观察验证；≤2 条 → 放弃。

---

## 与普通"品牌报告模板"的区别

- **先钉品类边界**：`本分析中的 [品类] = 包含…，不含…`。边界不清，来源数据能差几倍。
- **看价格带分布，不是竞品价格列表**：各价位段的销量占比、销售额占比，以及利润落在谁那里。
- **每个数字带收据**：`[确认]` / `[推断]` / `[不确定]` / `[数据缺口]` + 来源 + 日期。
- **声量 ≠ 销量 ≠ 利润**：赢了流量、输了毛利，不算赢。
- **建议落成四要素**：价格带 + 人群 + 渠道 + 差异点。禁止「加强品牌建设」。
- **必须有反证**：什么会让这个结论错？哪个是致命假设？

---

## 什么时候触发

- 「分析一下这个品牌」「品牌诊断」「品牌体检」
- 「这个品类怎么样」「看一下价格带和利润结构」
- 「帮我选品」
- English: "analyse brand X", "brand diagnosis", "how is this category doing"

---

## 里面有什么

```
brand-analysis/
├── SKILL.md                主流程：定单（Mode A/B/C）→ 品类层 → 品牌层 → 合成 → 裁决
└── references/
    ├── category-layer.md   品类六维：指标、公式、四象限、利润池链、判定
    ├── brand-layer.md      品牌八维：审计问题、1–5 评分锚点、评分总表
    └── report-template.md  Mode A / B / C 三套报告骨架
```

---

## 安装

1. 把 `brand-analysis/` 文件夹拷进你的 agent 的 skills 目录：

| Agent | 全局（用户级） | 单项目 |
|---|---|---|
| **WorkBuddy** | `~/.workbuddy/skills/` | `.workbuddy/skills/` |
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` |
| **Codex / 其他 Agent Skills agent** | 见对应 agent 文档 | 同上 |

2. 重载 skill。自然语言说需求，或直接 `/brand-analysis`。

### 可选数据层

只有 Markdown —— **不含任何 API key、不含凭证**。用内置网页搜索即可运行。要拿社媒实时证据时引用可选配套 skill（`agent-reach`、`scrapecreators-api`，以及 `competitor-social-research`、`ad-library-teardown`、`comment-mining`）。没装不影响运行：skill 会标 `[数据缺口]`，不猜。

---

## 输出语言

skill 指令用中文书写、保留英文术语（CAC、LTV、SKU、POD/POP…）。报告可以纯中文交付，也可以 **英文在前、中文对照** 交付客户。

---

## 致谢

方法改编自三个 MIT 开源 skill 库：[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)、[ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills)、[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)。详见 [CREDITS.md](CREDITS.md)。

## 许可

[MIT](LICENSE) © 2026 nyctocereusnicola
