---
name: brand-analysis
description: "Brand and category analysis for consumer brands (beauty, personal care, wellness, baby and kids, FMCG): diagnoses a brand on two layers — category economics (size and penetration, price bands and profit pool, category concentration, consumer choice logic, supply chain, lifecycle signals) and brand position (equity, positioning, product and price architecture, channel, content engine, reviews, visual identity, unit economics) — then returns a verdict, the profit pool the brand sits in, and the position it can win. Use when asked to analyze or diagnose a brand, assess a category, check a price band or profit structure, do a brand audit, or decide whether a category is worth playing in. 中文触发：品牌分析、品牌诊断、品类分析、这个品类怎么样、价格带、利润结构、品牌定位、品牌体检、选品、这个品牌能不能做起来. Not for single-market entry verdict (market-analysis) or competitor teardown (competitor-analysis)."
agent_created: true
---

# Brand Analysis — 品牌分析（品类经济 × 品牌诊断）

## 这个 skill 交付什么

回答两个问题，给一个判定：

1. **品类层（Category）**：这个品类里能不能赚到钱？—— 钱在哪个价格带、被谁拿走、还剩多少、在增量还是存量。
2. **品牌层（Brand）**：这个品牌站在哪个位置、护城河是什么、能不能赢。

> 品牌分析 ≠ 品牌故事好不好看。**缺品类层的品牌分析是拍脑袋，缺品牌层的品类分析是空谈。**

一句话结论的模板：

> 「[品牌] 在 [市场] 的 [品类] 中处于 [价格带 + 定位] 位置；利润池主要来自 [某环节]；最大优势是 [ ]，最大风险是 [ ]；可站的位置是 [ ]。」

## 路由

| 用户真正想问 | 使用 |
|---|---|
| 某个国家/市场值不值得进、市场规模多大 | `market-analysis` |
| **这个品牌怎么样 / 这个品类能不能做 / 价格带和利润结构 / 品牌定位 / 选品** | **brand-analysis（本 skill）** |
| 对手是谁、他们怎么打、空隙在哪 | `competitor-analysis` |
| 用户只给了一串竞品名字要"对比" | 转 `competitor-analysis`（本 skill 负责单品牌纵深诊断） |

## 七条不可妥协

1. **品类边界先钉死**：品牌属于哪个品类、包含什么、不包含什么（如：卫生巾 vs 护垫；婴儿纸尿裤 vs 成人失禁用品；彩妆 vs 护肤）。边界模糊时，不同来源能差出好几倍。
2. **每个数字带来源锚点**：`[确认]`（URL+日期）/ `[推断]`（写算式）/ `[不确定]`（标验证方式）/ `[数据缺口]`。禁用训练记忆充当事实。
3. **价格带分布 ≠ 竞品价格列表**：要看 各价格段的销量占比与销售额占比，以及利润落在谁那里。
4. **先看利润，再看声量**：声量 ≠ 销量 ≠ 利润。能赚钱的位置才是位置。
5. **结论先行**：每个维度先写结论句，再给证据；最后给含义（So what）。
6. **建议必须落成可执行的四要素**：位置（价格带）+ 人群 + 渠道 + 差异点。禁止"加强品牌建设"。
7. **必须有反证**：什么会让这个结论错？哪个数据是致命假设？

## 工作流

### Phase 0 — 定单、定边界

先判断这张单属于哪种，然后只问缺的关键项（最多 4 个问题）：

| Mode | 触发 | 交付物 |
|---|---|---|
| **A 品牌诊断** | "分析一下这个品牌 / 品牌体检 / 这个品牌怎么样" | 品类层 + 品牌层 + 可站位置 |
| **B 品类机会 / 选品** | "这个品类怎么样 / 值不值得做 / 帮我选品" | 品类层 6 维 + 选品 5 筛 |
| **C 新品牌定位** | "我要做一个新品牌 / 从 0 到 1" | 品类层 + 空位 + 定位选项（3 个） |

必问（缺了才问）：① 品牌名 / 或品类名 ② 市场（国家/区域）③ 品类边界（含 / 不含）④ 用途（客户提案 / 内部决策 / 投决 / 选品）。

**确定品类边界句**：`本分析中的 [品类] = [包含…]，不含 [排除…]。` 写进报告第 1 节。
**数据快照日**：as of `[YYYY-MM]`。

### Phase 1 — 品类层（六维，必须逐项回答）

完整问题清单与指标公式见 `references/category-layer.md`。每维只写三行：**结论 → 证据 → 含义**。

| 维度 | 必须回答 | 关键指标 |
|---|---|---|
| **C1 品类规模与渗透率** | 品类占大类多少？渗透率到顶了吗？是增量还是存量？ | 市场规模（金额 + 销量双口径）、3–5 年 CAGR、占上层品类比重、渗透率（目标用户 / 门店）、阶段（导入/成长/成熟/衰退） |
| **C2 价格带与利润结构** | 各价位谁在买？钱赚在哪一环？ | 低/中/高价段的销量与销售额占比、价格带迁移方向（升级/降价/高端下沉）、价值链利润分配（原料/生产/品牌/渠道）、品类毛利率与净利率、退货/损耗/售后成本 |
| **C3 品类内竞争格局** | 谁定义了这个品类？渠道谁说了算？ | CR3/CR5 及变化、头部定位与 SKU 结构、新品数量与存活率、渠道结构（线上/线下/分销 占比 + 主导方）、进入壁垒（品牌/配方/供应链/渠道/规模） |
| **C4 消费者选择逻辑** | 消费者在几个品牌之间怎么挑？为什么换？ | 决策因素排序、使用场景与频次、复购周期、忠诚度 / 切换成本、好评集中点、差评集中点、搜索与内容热度（品类词 / 品牌词 / 场景词） |
| **C5 供给与供应链** | 能不能做出来、成本控得住吗？ | 主要产地与产能、产能利用率、原材料价格走势与稳定性、OEM 成熟度 / MOQ / 打样周期、认证与质检成本、供应集中度 |
| **C6 生命周期与趋势信号** | 正在上升，还是正在被替代？ | 新品节奏与技术迭代、替代品/互补品动态、政策与标准变化、平台规则变化、头部动作（扩产/降价/并购/退出） |

**两个必做判断**：
- **增量 vs 存量**（渗透率 × 增速 四象限，见 `references/category-layer.md`）：增量靠拉新教育，存量靠抢份额/替代/提价，打法完全不同。
- **利润池位置**：这个品类的利润集中在 上游 / 制造 / 品牌 / 渠道 哪一段？你要做的那一段拿得到吗？

### Phase 2 — 品牌层（八维，Mode A / C 必做）

详细审计问题与评分锚点见 `references/brand-layer.md`。每维给 1–5 分 + 证据 + 来源。

| 维度 | 看什么 | 数据来源 |
|---|---|---|
| **B1 品牌资产与认知** | 知名度/认知度、品牌搜索量占品类搜索量的比例（share of search）、社媒体量、被提及语境、品牌联想 | Google Trends、平台站内搜索、DataForSEO（如可用）、ScrapeCreators |
| **B2 定位与差异化** | 定位陈述（为谁 / 解决什么 / 凭什么 / 相比谁）、目标人群、品类参照、差异点（POD）与共同点（POP）、承诺的证据、跨触点一致性 | 官网、包装、详情页、社媒简介 |
| **B3 产品与价格架构** | SKU 矩阵、价格阶梯、hero SKU、价格带覆盖 vs 品类价格带（覆盖 / 空白 / 重叠）、规格与包装、创新管线 | 官网/平台店铺/包装 |
| **B4 渠道与分销** | 渠道结构（线上平台 / 线下 / 分销）、平台排名与评价数（数字货架可见度）、线下覆盖、渠道利润率与账期 | 平台类目页、渠道商访谈、公开报道 |
| **B5 内容与增长引擎** | 内容柱、发布节奏、爆款率（outlier vs 自身中位数）、投放角度（广告库）、KOL 层级、搜索布局、落地页 | ScrapeCreators（profile/posts/ads）、`competitor-social-research`、`ad-library-teardown` |
| **B6 口碑与真实评价** | 评分与评价数、好评主题、差评主题、未满足需求、投诉与退货原因、复购驱动 | 平台评价、Reddit、XHS、评论抓取（`comment-mining`） |
| **B7 视觉与识别** | logo、包装、色彩、字体、家族一致性、货架识别度、视觉价格感（是否与定价匹配） | 实物/官网/店铺图（**只描述观察，不越权做设计改稿**） |
| **B8 单位经济** | 售价、成本结构、贡献毛利率、CAC/LTV（如可得）、渠道成本、价格弹性 | 公司披露、访谈、行业基准、平台佣金 |

**评分锚点**：1 = 明显缺失/落后 ｜ 3 = 及格、与品类平均持平 ｜ 5 = 品类标杆。

### Phase 3 — 合成（五个产出）

1. **品牌坐标**：横轴 价格带，纵轴 差异化/定位（文字或表），标出品牌位置与主要对手位置。
2. **利润池地图**：价值链各环节拿走多少毛利（表）→ 该品牌站在哪一段、拿到哪一段的钱。
3. **三句话判断**：
   - 品类是增量还是存量？
   - 品牌的位置有没有利润？（价格带是否有钱、毛利是否被渠道吃掉）
   - 护城河 / 被替代风险是什么？
4. **可站的位置**（Mode A/C）：1–3 个 repositioning 选项，每个写 `位置 + 人群 + 渠道 + 差异点 + 成立条件 + 需要的证据`。
5. **反证**：如果哪个数据不成立，结论会翻转？

### Phase 4 — 裁决

**Mode A / C 裁决矩阵**（品类层 × 品牌层）：

| 品类层 | 品牌层 | 结论 | 动作 |
|---|---|---|---|
| 可行 | 强/可守 | **可投/可做（守）** | 放大优势，防替代 |
| 可行 | 弱 / 位置不对 | **可做但需换位置** | 给 1–3 个 repositioning 选项 |
| 不可行（存量/衰退/利润被吃光） | 强 | **换赛道/换品类** | 迁移品牌资产 |
| 不可行 | 弱 | **不做 / 不投** | 止损或退出 |

**品类层 6 道判断（任一为"否"→ 暂缓，并写解决方式）**：
1. 品类够大、还在增长吗？
2. 价格带里有我的位置吗？利润结构能支撑我吗？
3. 竞争格局里有空隙、渠道能触达吗？
4. 消费者真正的选择逻辑是什么，我的产品对得上吗？
5. 供应链做得到、成本扛得住吗？
6. 这个品类在上升，还是在被替代？

**Mode B 选品 5 筛**（逐条 是/否 + 证据）：

| # | 筛子 | 判定依据 |
|---|---|---|
| 1 | 需求已验证且在增长 | 销量/搜索/复购有真实增速，非"预测增长" |
| 2 | 复购周期稳定 | 复购周期可测、非一次性猎奇 |
| 3 | 存在未被满足的细分需求 | 差评/搜索/评论里有集中的未满足点 |
| 4 | 本地竞争尚未形成垄断 | CR3 不高，或高集中但有空隙 |
| 5 | 单位经济模型能跑通 | 贡献毛利、CAC、回本周期算得过来 |

结论：≥4 条"是" → 优先；3 条 → 观察/验证；≤2 条 → 放弃或换细分。包装、价格带、渠道结构作为"能不能差异化"的辅助判断。

### Phase 5 — 报告

骨架见 `references/report-template.md`。输出顺序：

```
0. 裁决框：一句话结论 + 三句话判断 + 置信度 + 反证
1. 品类边界与口径
2. 品类层六维（每维：结论 → 证据 → 含义）
3. 品牌层八维（评分表 + 关键证据）
4. 利润池地图与价格带图
5. 品牌坐标与可站位置（1–3 个）
6. 风险、反证与验证计划
7. 来源清单（URL + 日期）
```

### 输出标准（交付前逐条勾）

- [ ] 第一屏有一句话结论 + 裁决，不是"情况比较复杂"
- [ ] 品类边界写清了（包含 / 不含）
- [ ] 每个数字有 `[确认]/[推断]/[不确定]/[数据缺口]` 与来源
- [ ] 价格带用的是 销量/销售额占比，不是品牌名单
- [ ] 有利润池/价值链条的分析（谁拿走钱）
- [ ] 区分了 声量 / 销量 / 利润
- [ ] 每条建议含 位置 + 人群 + 渠道 + 差异点
- [ ] 写了反证与致命假设
- [ ] 没有"提升品牌调性/加强品牌建设"这类空话
- [ ] 视觉判断只写观察，不替客户下设计结论

## 数据层（示例命令；参数详见 agent-reach / scrapecreators-api）

```bash
# 搜索（英/中/本地语言）
mcporter call 'exa.web_search_exa(query: "baby diaper category price band Indonesia 2025", numResults: 5)'
curl -s "https://r.jina.ai/https://example.com/page"

# 社媒/口碑
xhs search "[品牌/品类] 测评"
rdt search "[brand] review" --limit 10

# ScrapeCreators（需 SCRAPECREATORS_API_KEY）
curl -s "https://api.scrapecreators.com/v1/tiktok/profile?handle=..." -H "x-api-key: $SCRAPECREATORS_API_KEY"
```

- 上游/行业报告：Euromonitor、Nielsen、Statista、Mintel；上市公司年报（巨潮/SEC EDGAR）；国家统计局与行业协会。
- 平台数据：Amazon/Shopee/Lazada/TikTok Shop/Mercado Libre/noon 的类目页、销量榜、评价数。

## 相关 skill

- 数据层：`agent-reach`、`scrapecreators-api`
- 品牌层取证：`competitor-social-research`、`ad-library-teardown`、`comment-mining`、`outlier-post-finder`、`creator-profile-teardown`、`trend-discovery`
- 上游/下游：`market-analysis`（单一市场进入）、`competitor-analysis`（竞争深挖）、`pricing`、`marketing-plan`

## Resources

- `references/category-layer.md` — 品类层六维的指标、公式、问题清单、判定
- `references/brand-layer.md` — 品牌层八维审计问题与评分锚点
- `references/report-template.md` — 报告骨架（Mode A/B/C）
