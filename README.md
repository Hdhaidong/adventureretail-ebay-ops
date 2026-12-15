# Adventureretail eBay Ops Agent（v1.0 完整运营）

**eBay 运营官** —— 美国 eBay.com 渠道的**完整运营 Agent**。
= **Adventureretail Agent 标准底座** + `ebay-ops` v1.0 技能 + 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `ebay-ops` **v1.0**（21 模块完整运营） |
| 业务事实源 | `Hdhaidong/adventureretail-skills` |
| 渠道特性 | 渠道定位长尾/清库存（低门槛）；佣金为近似值（UNVERIFIED）不得报价；汽配工具为强项。 |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 角色 / 21 模块索引 / 契约 / 流程 / 已核验事实 / 红线 |
| `templates/modules.md` | **21 模块完整 SOP**（目标 → 输入 → 步骤 → 输出模板 → 检查清单 → 禁止） |
| `channels/ebay-com.md` | 渠道事实（底稿 2026-10-03；未在线复核） |
| `examples/e2e-ebay-ops-pack.md` | 端到端样例 |
| `pack.json` / `VERSION` | 1.0.0 |

## 已核验事实（底稿 2026-10-03）

- 注册即卖（low barrier）（ecom-ops-us channels.md · 2026-10-03）
- 佣金：多数类目约 13.25%（精确值 UNVERIFIED）（同上）
- 定位：长尾/清库存；汽配工具强项（同上）
- 广告：eBay Promoted Listings（同上）
- 优先级：Amazon(FBA) → Walmart → eBay（长尾）（同上）

## 数据缺口（⬜）

佣金精确值（UNVERIFIED）· 平台分类/属性模板 · 卖家考核政策 · 大促提报入口/截止 · 退货口径/费用 · 广告规则/费用

## 红线

半自动（不注册/不进后台/不投放/不持凭据，后台操作写人工执行清单）；数据纪律（来源+核验日期+UNVERIFIED 显式）；不宣称已上线；不承诺过审/流量；⬜ 禁报价；写边界仅工作区 markdown。

**公开发布 · 可自行下载 · 未签名（无代码签名证书）**

## 数据抓取（2026-12-15）

- 链接清单：`data/links.ebay-com.csv`（candidate，需人工核实）
- 抓取：`powershell -ExecutionPolicy Bypass -File scripts\fetch-links.ps1 -Keyword "xxx"` → `data\snapshots\<日期>\` + `status.csv`（公开页、低频、无登录、无凭据）
