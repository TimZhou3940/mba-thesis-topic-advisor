# MBA Thesis Topic Advisor

> Turn real business-management problems into viable MBA thesis topic candidates and proposal-ready frameworks.

MBA Thesis Topic Advisor is an AI skill for MBA, EMBA, and business administration master's students who need to choose a viable thesis topic and prepare for the opening proposal stage.

It uses a gated workflow to prevent premature topic generation when key information is missing. The skill guides users through minimum input collection, negative-list screening, candidate topic generation, feasibility scoring, mentor-style review, proposal skeleton creation, and real advisor feedback iteration.

This skill is designed for practical, enterprise-based, problem-oriented MBA thesis work. It does not replace real academic advisors, school templates, or academic integrity requirements.

## 中文简介

MBA Thesis Topic Advisor 是一个面向工商管理硕士论文选题与开题准备的 AI Skill。

它采用“闸门式工作流”：先确认学校要求、研究对象、问题方向、专业方向和可用材料是否清晰，再进入候选题生成、可行性评分、导师视角质询和开题报告骨架生成。

这个 skill 适合用于开题前的选题准备和导师沟通，不替代真实导师、学校模板或学术规范。

## What This Skill Does

This skill helps users:

- Collect the minimum information needed for MBA thesis topic selection
- Stop early when school requirements, research object, or evidence base are unclear
- Generate visible candidate topics instead of hidden black-box recommendations
- Score topic feasibility across compliance, focus, evidence, theory fit, actionability, and user fit
- Simulate mentor-style review from topic standards, methodology, discipline, practice, and blind-review risk perspectives
- Produce proposal skeletons with concise writing directions and source paths
- Iterate after real advisor feedback

## What This Skill Does Not Do

This skill does not:

- Guarantee thesis proposal approval
- Replace your real advisor or school requirements
- Fabricate companies, data, interviews, questionnaires, or feedback
- Write a final thesis without evidence
- Encourage users to upload confidential company data

## Workflow

```text
Stage 0: Minimum Input
Stage 1: Negative-List Gate
Stage 2: Candidate Topic Generation
Stage 3: Feasibility Scoring
Stage 4: Mentor-Turn Review
Stage 5: Best Topics and Proposal Skeleton
Stage 6: Real Advisor Feedback Iteration
```

The workflow is intentionally gated. If required information is missing, the skill should stop and explain what must be clarified before continuing.

## Quick Start

Use the skill by asking your AI assistant to run the MBA thesis topic workflow, then answer the minimum input card.

Example prompt:

```text
Please use the MBA Thesis Topic Advisor skill to help me evaluate possible MBA thesis topics. Start with the minimum input stage.
```

For Chinese users:

```text
请使用 MBA Thesis Topic Advisor skill 帮我做工商管理硕士论文选题评估。先从最小输入阶段开始。
```

## Installation

Copy this repository, or at least `SKILL.md`, into a skill directory supported by your AI assistant.

Example layout:

```text
skills/
  mba-thesis-topic-advisor/
    SKILL.md
```

Then ask your AI assistant to use the skill for MBA thesis topic selection or opening-proposal preparation.

## Examples

See the `examples/` folder:

- `minimum-input.zh.md`
- `stopped-by-negative-gate.zh.md`
- `candidate-topics.zh.md`
- `mentor-turn-review.zh.md`

The examples are simplified and anonymized. Do not treat them as school-approved templates.

## Feedback

Real user feedback is especially valuable for improving the gate rules, data-type explanations, scoring criteria, and mentor-turn review format.

Please use the GitHub issue template when reporting feedback. Do not include confidential company data, real advisor names, personal identifiers, or non-public school documents.

The most useful feedback is where the skill:

- Stopped too early
- Failed to stop when information was insufficient
- Recommended an unrealistic topic
- Misunderstood available data
- Gave unclear scoring or mentor feedback
- Failed to integrate real advisor feedback

## License

MIT License. See `LICENSE`.
