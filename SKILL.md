---
name: scenario-analyzer
description: "新闻情景推演：拿一条新闻标题做 18 个月推演——一阶/二阶/三阶影响、受益与受损的行业和股票、反面观点（critique），用两个角色（情景分析师 + 策略审阅者）互相挑刺。用户说「这条新闻长期怎么看」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# scenario-analyzer（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「这条新闻长期意味着什么」「如果美联储降息，一年半后谁受益」
- **不用**：短线涨跌预测
- **不用**：只给结论不给推理

## 怎么做

1. 一阶：直接影响的行业/公司。
2. 二阶：供应链、替代品、成本端。
3. 三阶：监管、竞争格局、资金面变化。
4. 列受益/受损清单 + 反面观点 + 「什么信号说明推演错了」。

## 规则

- 每一阶都要写依据；假设明说。
- 必须包含反方论点。
