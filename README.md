# today-backlink-audit

```yaml
skill: backlink-audit
repo: https://github.com/AlibabaDamo888/today-backlink-audit
for: Today (todayai.cn) local skill
category: seo
what: "外链体检：不用付费工具，默认吃 Google Search Console 的链接报告或你导出的 Ahrefs/Semrush/Majestic CSV，看引荐域质量、锚文本分布、可疑链接与竞品差距。"
use_when:
  - "查外链结构有没有风险"
  - "有 GSC 导出的链接数据想分析"
  - "想知道锚文本是不是太单一"
not_for:
  - "买外链或发外链"
  - "站内技术 SEO（用 seo-audit）"
triggers:
  - "查下我们的外链"
  - "外链有没有问题"
  - "锚文本分布怎么样"
  - "分析下导出的 backlink CSV"
skill_path: ~/.today/skills/user/backlink-audit/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-backlink-audit.git ~/.today/skills/user/backlink-audit
commands:
  - "读 references/upstream-skill.md 的完整流程（nowork-studio/notfair-plugin）"
input: "GSC 链接导出或外链 CSV"
output: "外链体检报告 + 行动清单"
runtime: "纯提示词（能读文件）"
upstream: https://github.com/nowork-studio/notfair-plugin
upstream_stars: "4457"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin)（2026-12-28：4457 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-backlink-audit.git ~/.today/skills/user/backlink-audit
```

「这是 GSC 导出的外链 CSV，帮我体检」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin)

## 许可证

MIT，见 `LICENSE`。
