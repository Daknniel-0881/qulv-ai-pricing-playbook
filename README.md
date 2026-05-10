# qulv-ai-pricing-playbook

> 给 AI 战略咨询 / 企业培训 / AI 工具定制 / Fractional CAIO 顾问业务用的「报价决策引擎」,以 Claude Code Skill 形式开源。
> A battle-tested pricing decision engine for AI consulting / training / tool customization / fractional CAIO businesses, packaged as a Claude Code Skill.

适合独立 AI 顾问、AI 培训机构、企业 AI 转型陪跑团队、AI 教育从业者使用。解决「不知道怎么报价 / 不敢报高价 / 客户砍价无招架 / 续约钩子缺失」四大核心问题。

---

## 关于作者

这个开源工具来自我们的企业 AI 服务实践——

我们核心提供**企业 AI 服务**,具体业务包括:

1. **企业 AI 培训**
2. **企业 AI 转型咨询**
3. **落地工具搭建、AI 工具定制及 Skill 定制**
4. **企业 AI 转型全程陪跑**

感兴趣可扫码添加微信 👇

![扫码添加微信](./assets/poster.png)

---

## 这是什么 | What this is

一个完整的 Claude Code [Skill](https://docs.claude.com/en/docs/claude-code/skills) (`pricing-evaluator`),把 Claude 变成 AI 咨询业务的「报价军师」。把 `pricing-evaluator/` 整个目录扔进 `~/.claude/skills/`,任何包含「客户报价 / 设计方案 / 价格 / Grand Slam / Value Ladder / 招标 / 续约 / 对赌」等触发词的对话,Claude 会自动调用这套方法论给出三档报价。

A self-contained Claude Code Skill that turns Claude into a **pricing strategist** for B2B/B2C AI consulting businesses. Drop the `pricing-evaluator/` folder into `~/.claude/skills/` and Claude will auto-trigger whenever you say "price this", "客户报价", "设计套餐", "Grand Slam Offer", "Value Ladder", etc.

---

## 内容结构 | What's inside

```
pricing-evaluator/
├── SKILL.md                          # 主入口:元公理 + 8 大公理 + 7 大谈判模式 + 业务谱系价格带
└── references/
    ├── dbs-business-philosophy.md    # ★【v7.2 新增】DBS 商业哲学融合层(定价即产品/伪概念拆解/奥派经济学/客户心理 4 信号)
    ├── pricing-anchors-wayne-2026.md # ★【v7.1 新增】Wayne InsightSpring 白皮书定价体系(TFSM/FLA/TAA/DSA + 规模分层锚点)
    ├── pricing-model.md              # 价格公式、客户类型系数、模块化报价底盘 M01-M14
    ├── case-bank-2026.md             # 同行案例锚点(国内独立顾问 / 海外 Cohort 课 / 公开招标 9 案例)
    ├── sop-cookbook.md               # 报价单 / SOW / 对赌 / 退款 / 合同 8 条款全套模板
    ├── negotiation-and-renewal.md    # 谈判 5 心法 + 8 大异议话术 + 续约 / 加购 / 老客流失救火
    └── _legacy-case-history.md       # 旧版 v6 案例归档(供溯源/对比)
```

---

## 方法论亮点 | Core methodology highlights

### ⚡ 元公理「定价即产品」 | Meta-Axiom (v7.2 新增)

**「定价本身就是产品设计。¥399 季费社群和 ¥18.8 万旗舰陪跑不是同一个产品的两个价格,是两个完全不同的产品。」**

价差锚:相邻价位至少 5 倍,引流款和利润款 10 倍最佳。改价 = 重设计交付,不是简单打折。

### 8 大定价公理 | 8 Pricing Axioms
1. 价值定价 > 成本定价 > 时间定价(按人天报价 = 永远卷不出红海)
2. 三档同时报(Anchor-Decoy 结构,单一报价成交率只有三档的 40%)
3. 锚定先行(永远先报最高档,留砍价空间)
4. 续约钩子必谈(Fractional CAIO 月费机制)
5. 大单走阶段化拆分(诊断 → 战略 → 落地三阶段)
6. C 端 / B 端双轨独立漏斗(混算 ROI 必死)
7. **Grand Slam Offer 价值堆叠 ≥ 10× 价格**(Hormozi 公式:Dream × Likelihood ÷ Time × Effort)
8. **信息不对称即溢价来源(DSA 公理 · v7.1 新增)** — Wayne 白皮书三因子: 需求真实(D)+ 供给门槛低(S)+ 信息不对称(A) → 高质量服务商凭 4 特征(真实落地案例 / 自身重度 AI 用户 / 方法论沉淀 / 过程数据可查)收溢价,无需打折求成交

### 整合的外部方法论框架 | External Frameworks Integrated
- **DBS dontbesilent 商业工具箱 v2.8**(v7.2 新增)— 商业模式 7 项检验 / 维特根斯坦伪概念拆解 / 奥派经济学主观价值论 / 5 重对标过滤 / 慢即是快 5 公理 / 阿德勒客户心理 4 信号
- **Wayne InsightSpring 2026 企业 AI 转型白皮书**(v7.1 新增)— TFSM 接入点筛选 / FLA 自由度 - 杠杆度矩阵 / TAA 心腹叙事 / DSA 三因子 / 1-10/10-50/50-500 规模分层预算锚
- **Hormozi Grand Slam Offer**(《$100M Offers》)— Value Stack + 5 步打包公式
- **Russell Brunson Value Ladder 7 层**(¥0 → ¥300 万阶梯漏斗)
- **模块化报价底盘**(M01-M14 标准模块 × 客户类型系数 × 复杂度系数 × 紧急度系数)
- **公开招标 9 案例锚点**(¥1.44 万 → ¥496.8 万,中国政府/国央企采购公开数据)
- **合同 8 条款审查**(Scope / IP / Data / Payment / Refund / NDA / Liability / Force Majeure)
- **Cohort 课定价对标**(Maven $3-15K / Reforge $7K / CBC $1.5-10K)

---

## 如何使用 | How to use

### Option A:作为 Claude Code Skill(推荐)

```bash
# 1. Clone
git clone https://github.com/Daknniel-0881/qulv-ai-pricing-playbook.git
cd qulv-ai-pricing-playbook

# 2. Install as Claude Code Skill
mkdir -p ~/.claude/skills/pricing-evaluator
cp SKILL.md ~/.claude/skills/pricing-evaluator/
cp -r references ~/.claude/skills/pricing-evaluator/

# 3. 在 Claude Code 任意会话里说:
#    "帮我给某客户报个价" / "设计一个 ¥10 万陪跑套餐" / "这个客户砍价怎么办"
#    → Skill 会自动激活
```

### Option B:作为知识参考(适合非 Claude Code 用户)

直接阅读 `SKILL.md` + `references/` 7 个 MD 文件,人工套用方法论给客户报价。完全自包含,不依赖任何运行时。

---

## 适用场景 | Use cases

✅ AI 战略咨询顾问给客户出报价单
✅ 独立顾问做 Fractional CAIO 月费谈判
✅ AI 教育从业者设计 Value Ladder(社群 → 训练营 → 高阶定制)
✅ 企业内训师设计培训套餐(单场 / 季度 / 年框)
✅ AI 工具定制服务报价(Skill 单品 / Agent 系统 / 平台化)
✅ 国央企招投标响应(锚定 ¥80-300 万段)
✅ 老客户续约 / 加购铺垫 / 客户流失救火
✅ 砍价异议处理(8 大典型异议 + 实战话术)

❌ 不适用:纯 SaaS 标品 / 电商 / 实物商品定价(本 Skill 聚焦 AI 服务业 / 知识付费)

---

## 客户层级覆盖 | Customer segments covered

| 层级 | 体量 | 价格带示例 |
|------|------|-----------|
| L1 超级个体 / IP 博主 | 1 人 | ¥3-25K 工作流定制 |
| L2 中小企业 | <50 人 | ¥1-5 万战略 / ¥3-8 万培训 |
| L3 中型企业 | 50-500 人 | ¥10-30 万战略 / ¥15-30 万培训 / ¥10-50 万定制 |
| L4 上市公司 | 500+ 人 | ¥50-150 万战略 / ¥80-300 万定制 / ¥30-80 万年框 |
| L5 国央企 | 招标制 | ¥80-300 万战略 / ¥150-500 万定制 / ¥100-300 万年框 |

---

## 版本 | Versioning

**v7.2**(2026-05-10)— 当前版本 ★
- 融入 **DBS dontbesilent 商业工具箱 v2.8** 核心哲学
- 元公理「定价即产品」(8 公理之上的最高定价哲学锚)
- 商业模式 7 项检验(报价前过滤接不接单)
- 维特根斯坦伪概念拆解(AI 转型/赋能/IP 化/战略级 6 类伪概念)
- 奥派经济学定价底座(主观价值论 / 米塞斯人类行为学 / 哈耶克知识分散性)
- 客户心理 4 信号诊断(执行模拟器/思考手淫/方向跳跃/知识上瘾)
- 慢即是快 5 公理 → 高价值客户战略
- 新增 `references/dbs-business-philosophy.md`(DBS 哲学融合层完整文档)

**v7.1**(2026-05-09)— Wayne 白皮书定价体系融入
- 第 8 公理「信息不对称即溢价来源(DSA)」
- TFSM 接入点筛选 / FLA 自由度 - 杠杆度矩阵 / TAA 心腹叙事
- 1-10 / 10-50 / 50-500 规模分层预算锚点
- 新增 `references/pricing-anchors-wayne-2026.md`

**v7.0**(2026-05)— Hormozi + Brunson 体系整合
- Grand Slam Offer 价值堆叠 + Value Ladder 7 层
- 模块化报价底盘 M01-M14
- 公开招标 9 案例锚点 + 合同 8 条款审查
- 学员变员工双层架构合规(培训关系 + 项目协作)
- 三条收入线协同模型(现金流 / 能力 / 升级)

**v6.0**(2026-04)— 双轨矩阵基线
**v5.0**(2026-03)— B 端 5 公理初版

---

## 致谢 | Acknowledgments

This Skill stands on the shoulders of:
- **Alex Hormozi** — *$100M Offers*(Value Stack + Grand Slam Offer 公式)
- **Russell Brunson** — *DotCom Secrets / Expert Secrets*(Value Ladder 7 层)
- **Maven / Reforge / CBC**(海外 Cohort 课定价对标)
- 中国公开政府采购招标数据(¥1.44 万 → ¥496.8 万 9 案例锚点)
- 国内独立 AI 顾问真实成交价(王煜全 / 吴军 / 何明科 / 亦仁 / 混沌等公开/传闻数据)

---

## 协议 | License

MIT License — see [LICENSE](./LICENSE).

Free to use, modify, redistribute, and embed in commercial products. Attribution appreciated but not required.

允许商用 / 修改 / 二次封装 / 嵌入产品。署名鼓励但非强制。

---

## 贡献 | Contributing

Issues and PRs welcome. Especially valuable contributions:
- 新增同行案例锚点(标注【挂牌】/【成交】/【传闻】区分可信度)
- 新增谈判异议话术(场景 + 对话样板 + 底线红线 三段式)
- 新增合同条款模板(各国/各行业差异化)
- 翻译(目前 SKILL 主体为中文,价值主张说明双语)

提 Issue 描述真实场景,提 PR 直接改 MD。所有改动尽量保持「客户类型 × 业务线 × 价格带」三维结构不被破坏。

---

## ⚠️ 免责声明 | Disclaimer

本仓库提供的是方法论与参考模板,不构成法律 / 税务 / 财务意见。所有合同模板与定价模型仅作参考结构,真实客户合同请务必咨询本国持牌律师 / 税务师 / 财务顾问。

This is a methodology playbook, not legal/tax/financial advice. All contract templates and pricing models are reference structures only. Always consult qualified legal/tax counsel before using contract templates with real clients in your jurisdiction.
