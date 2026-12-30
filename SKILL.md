---
name: backlink-audit
description: "外链体检：不用付费工具，默认吃 Google Search Console 的链接报告或你导出的 Ahrefs/Semrush/Majestic CSV，看引荐域质量、锚文本分布、可疑链接与竞品差距。用户说「查下我们的外链」时用。"
metadata:
  version: "today.1"
  today:
    category: seo
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# backlink-audit（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：查外链结构有没有风险
- **用**：有 GSC 导出的链接数据想分析
- **用**：想知道锚文本是不是太单一
- **不用**：买外链或发外链
- **不用**：站内技术 SEO（用 seo-audit）

## 怎么做

1. 收数据：GSC 链接报告或外链导出 CSV（没有就先说要导什么）。
2. 看引荐域：数量、质量、集中度、异常新域。
3. 看锚文本：品牌词/精确词/长尾比例是否自然。
4. 给风险清单与行动（该加的、该拒的、该加强的）。

## 规则

- 没有数据就说明需要什么，不编外链数据。
- 不推荐买链接等违规做法。
