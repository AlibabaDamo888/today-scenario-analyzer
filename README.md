# today-scenario-analyzer

```yaml
skill: scenario-analyzer
repo: https://github.com/AlibabaDamo888/today-scenario-analyzer
for: Today (todayai.cn) local skill
category: finance
what: "新闻情景推演：拿一条新闻标题做 18 个月推演——一阶/二阶/三阶影响、受益与受损的行业和股票、反面观点（critique），用两个角色（情景分析师 + 策略审阅者）互相挑刺。"
use_when:
  - "「这条新闻长期意味着什么」「如果美联储降息，一年半后谁受益」"
not_for:
  - "短线涨跌预测"
  - "只给结论不给推理"
triggers:
  - "这条新闻长期怎么看"
  - "如果发生会怎样"
  - "推演一下影响"
  - "谁会受益"
skill_path: ~/.today/skills/user/scenario-analyzer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-scenario-analyzer.git ~/.today/skills/user/scenario-analyzer
commands:
  - "读 references/upstream-skill.md 的完整流程（tradermonty/claude-trading-skills）"
input: "一条新闻（标题/链接/摘要）"
output: "情景推演报告"
runtime: "纯提示词 + Today 联网"
upstream: https://github.com/tradermonty/claude-trading-skills
upstream_stars: "11,340"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（2026-12-28：11,340 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-scenario-analyzer.git ~/.today/skills/user/scenario-analyzer
```

贴一条新闻，说「推演一下 18 个月的连锁影响」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词；已按上游的双角色结构整理。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/references/headline_event_patterns.md
scripts/references/scenario_playbooks.md
scripts/references/sector_sensitivity_matrix.md
```

## 致谢

- 上游：[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

## 许可证

MIT，见 `LICENSE`。
