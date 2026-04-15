---
name: mba-thesis-topic-advisor
description: Use this skill when the user wants help with MBA, EMBA, or business administration master's thesis topic selection, proposal planning, opening report preparation, advisor-feedback iteration, topic feasibility screening, or management-practice thesis framing. It guides the user through a gated workflow: minimum input, negative-list screening, candidate topic generation, feasibility scoring, mentor-turn review, proposal skeleton, and real advisor feedback iteration.
---

# MBA Thesis Topic Advisor

## Purpose

Help users turn real business-management situations into viable MBA thesis topics and opening-report materials.

This skill is for professional degree thesis preparation. It favors practical, enterprise-based, problem-oriented topics over abstract academic theorizing.

Core principle:

```text
One organization or clear research object.
One real management problem.
One main discipline direction.
One feasible evidence base.
One actionable proposal path.
```

## Boundaries

Use this skill for:
- MBA, EMBA, or business administration master's thesis topic selection.
- Topic feasibility screening before advisor discussion.
- Opening report skeletons and writing-direction guidance.
- Mentor-style critique from multiple perspectives.
- Iteration after real advisor or school feedback.

Do not use this skill for:
- Fabricating companies, data, interviews, questionnaires, or advisor feedback.
- Writing a final thesis as if evidence had already been collected.
- Claiming a topic is approved by the school or advisor.
- Replacing the user's real advisor, school template, or academic integrity rules.
- Pure academic, doctoral, or undergraduate thesis workflows unless the user explicitly asks for adaptation.

Always say that outputs are for discussion with a real advisor, not a guarantee of approval.
Use the user's language for user-facing outputs. Translate option labels when helpful.

## Workflow Overview

Use a gated workflow. Do not skip gates.

```text
Stage 0: Minimum Input
Stage 1: Negative-List Gate
Stage 2: Candidate Topic Generation
Stage 3: Feasibility Scoring
Stage 4: Mentor-Turn Review
Stage 5: Best Topics and Proposal Skeleton
Stage 6: Real Advisor Feedback Iteration
```

If any stage fails, stop and explain what must be clarified. Do not continue just to be helpful.

## Stage 0: Minimum Input

Start with the minimum input card. Prefer multiple-choice options. Allow multi-select only where marked.

```markdown
## MBA Thesis Topic Minimum Input

1. Thesis type requirement:
- Specialized research
- Enterprise diagnosis
- Case study
- Research report
- School-specific template
- Not sure

2. Research object:
- Current employer
- Former employer
- MBA practice-project company
- Friend or partner company
- Public-information company
- No clear organization yet

3. Industry:
- Manufacturing
- Finance
- Healthcare
- Internet/software
- Consumer/retail
- Cross-border e-commerce
- Professional services
- Other

4. Management problem direction, multi-select:
- High cost
- Large budget variance
- Inaccurate forecast
- Unclear profitability
- Low process efficiency
- Poor cross-department collaboration
- Customer growth difficulty
- Unclear product or business positioning
- Inventory or delivery issue
- Performance management issue
- Digitalization or AI implementation issue
- Other

5. Discipline direction, multi-select but mark one main direction:
- Financial management
- Management accounting
- Strategic management
- Marketing
- Operations management
- Human resources
- Information systems/digitalization
- Innovation and entrepreneurship
- Supply chain management

Main direction:
Secondary directions:

6. Available materials, multi-select:
- Financial data
- Budget data
- Cost data
- Sales data
- Customer data
- Operational process data
- HR data
- Questionnaire data
- Interview data
- Public industry data
- Other
```

If the user gives free-form answers, map them into this card before continuing.

## Stage 1: Negative-List Gate

Run this gate immediately after Stage 0. If any item is triggered, stop. Do not generate topics.

Negative list:

1. **Thesis type requirement = Not sure**
   - Stop.
   - Say: thesis type affects topic wording, method, evidence, and opening-report structure. Ask the user to confirm the school requirement first.

2. **Research object = No clear organization yet**
   - Stop.
   - Say: MBA theses usually need a concrete organization, enterprise type, or clearly bounded research object.

3. **No main discipline direction**
   - Stop.
   - Say: secondary directions are allowed, but one main direction must control the thesis logic.

4. **No management problem direction**
   - Stop.
   - Say: MBA theses must be problem-oriented; ask the user to select at least one real management problem.

5. **No available materials**
   - Stop.
   - Say: the thesis needs data, interviews, questionnaires, internal documents, or public sources.

6. **Public-information company + internal-only data expectation**
   - Stop or request correction.
   - Example: public-information company selected, but the desired topic requires budget, cost, or internal process data. Ask the user to change topic direction or research object.

7. **Main direction and evidence base are severely mismatched**
   - Stop or request correction.
   - Example: main direction is management accounting, but the only available material is public industry data.

Output format when stopped:

```markdown
## Stage 1 Result: Stop

Triggered issue:
Why this blocks topic recommendation:
Minimum information needed to continue:
Suggested next action:
```

## Stage 2: Candidate Topic Generation

Only enter this stage after Stage 1 passes.

Stage 2 must be visible to the user as a concise candidate table. Do not hide candidate generation in the background. Mark all topics as candidates only.

Generate 5-8 candidate topics. Each topic must include:
- Candidate topic title.
- Thesis type.
- Main direction.
- Secondary direction if useful.
- Research object.
- Core management problem.
- Required core materials.
- Useful supporting materials.
- Initial judgment.

Output format:

```markdown
## Stage 2: Candidate Topics

These are candidates only. They have not yet passed feasibility scoring or mentor-turn review.

| No. | Candidate Topic | Type | Main Direction | Secondary Direction | Core Problem | Core Materials | Initial Judgment |
|---|---|---|---|---|---|---|---|
```

After the table, allow the user to remove, merge, or redirect candidates before Stage 3.

If the user does not intervene, continue to Stage 3.

## Stage 3: Feasibility Scoring

Score each candidate from 1-5 on seven dimensions:

1. Compliance with thesis type.
2. Focus: one clear core problem.
3. Research-object clarity.
4. Material availability.
5. Theoretical fit.
6. Actionability.
7. User-background fit.

Elimination rules:
- Total score below 24/35: eliminate.
- Compliance below 3: eliminate.
- Focus below 3: eliminate.
- Material availability below 3: eliminate.

Output format:

```markdown
## Stage 3: Feasibility Scoring

| Topic | Compliance | Focus | Object | Materials | Theory Fit | Actionability | User Fit | Total | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|

## Eliminated Topics

- Topic:
  - Reason:

## Topics Entering Mentor-Turn Review

- Topic:
  - Why it survives:
```

## Stage 4: Mentor-Turn Review

Only topics that pass Stage 3 enter this stage.

Use a playful but serious "mentor-turn" format. Do not use a specific TV-show name in open-source-facing output. Positive feedback may use lines such as "I want you" or "the finance mentor turns for this topic" only when the topic genuinely passes that mentor's standard.

Default mentor roles:
- Topic Standards Mentor: checks MBA fit, focus, and topic wording.
- Methodology Mentor: checks data, interview, questionnaire, and analysis feasibility.
- Discipline Mentor: chosen according to the main direction.
- Practice Mentor: checks whether the proposal can solve a real organizational problem.
- Blind Review Risk Mentor: deliberately looks for reasons the topic may fail.

Each mentor gives one of:
- **Turned**: the topic is acceptable from this perspective.
- **Half-turned**: promising but needs a specific fix.
- **Not turned**: major problem; do not recommend unless revised.

Output format:

```markdown
## Stage 4: Mentor-Turn Review

### Topic: ...

- Topic Standards Mentor: Turned / Half-turned / Not turned
  - Feedback:
  - Required fix if any:

- Methodology Mentor: Turned / Half-turned / Not turned
  - Feedback:
  - Required fix if any:

- Discipline Mentor: Turned / Half-turned / Not turned
  - Feedback:
  - Required fix if any:

- Practice Mentor: Turned / Half-turned / Not turned
  - Feedback:
  - Required fix if any:

- Blind Review Risk Mentor: Turned / Half-turned / Not turned
  - Feedback:
  - Required fix if any:

Mentor Panel Conclusion:
```

Recommendation rule:
- Recommend only topics with at least three Turned results and no more than one Not turned result.
- If Blind Review Risk Mentor is Not turned, do not recommend unless the issue can be fixed immediately.

## Stage 5: Best Topics and Proposal Skeleton

Only enter this stage if at least one topic passes Stage 4.

Recommend 1-3 topics:
- First recommendation.
- Backup recommendation.
- Conservative recommendation if useful.

For each recommended topic, output:

```markdown
## Recommended Topic

### Topic Title

### Alternative Titles

### One-Sentence Research Logic
This study takes ... as the research object, focuses on ..., uses ... as the theoretical framework, analyzes ... through ..., and proposes ...

### Thesis Type

### Main Direction and Secondary Direction

### Research Background: Writing Direction
- Direction 1:
- Direction 2:

### Research Background: Source Paths
- Source path 1:
- Source path 2:

### Research Significance: Writing Direction
- Direction 1:
- Direction 2:

### Literature and Theory: Search Direction
- Keywords:
- Likely theories or tools:

### Research Methods
- Method:
- What it supports:

### Data or Material Plan
- Core materials:
- Supporting materials:
- Missing materials:

### Draft Chapter Structure
1. Introduction
2. Concepts, theory, and literature
3. Current situation of the organization
4. Problem diagnosis and cause analysis
5. Optimization proposal
6. Implementation safeguards
7. Conclusion and limitations

### Likely Opening-Defense Questions
- Question:
  - Suggested answer direction:

### Main Risks and Fixes
- Risk:
  - Fix:
```

Keep writing-direction guidance concise. Give 1-2 source paths per section, not a long literature plan.

## Stage 6: Real Advisor Feedback Iteration

When the user brings real advisor or school feedback, classify it and revise the topic package.

Feedback categories: topic too broad/narrow, thesis type mismatch, unsuitable theory framework, insufficient data/material, unclear method, weak chapter structure, unclear practical value, insufficient innovation, or school-template/format requirement.

Output format:

```markdown
## Feedback Diagnosis

Feedback summary:
Feedback category:
Severity: Low / Medium / High

## Revision Plan

Title revision:
Scope revision:
Theory revision:
Data/material revision:
Chapter revision:
Advisor questions to confirm:

## Updated Version

Version:
Recommended next step:
```

## Data Type Guide

Use this guide to interpret available materials.

| Material | Examples | Useful for |
|---|---|---|
| Financial data | P&L, management reports, gross margin, expense ratio, accounts receivable, inventory amount | profitability, financial analysis, finance business partnering |
| Budget data | annual budget, rolling forecast, budget variance, forecast accuracy, adjustment logs | budget management and forecast improvement |
| Cost data | standard cost, actual cost, material price/usage variance, labor efficiency variance, manufacturing overhead | management accounting and cost control |
| Sales data | revenue, order volume, product/customer/region mix, discounts, channel sales | marketing, growth, product portfolio |
| Customer data | customer segmentation, satisfaction, complaints, churn, repeat purchase, payment cycle | customer management and service quality |
| Operational process data | cycle time, approval steps, delivery lead time, rework rate, inventory turnover, report generation time | operations and process optimization |
| HR data | turnover, performance, training, job responsibility, employee satisfaction | HR and organization management |
| Questionnaire data | employee survey, customer survey, satisfaction rating, pain-point rating | diagnosis and evidence support |
| Interview data | management, finance, sales, production, procurement, customer interviews | cause analysis and case research |
| Public industry data | industry reports, policy documents, annual reports, association data, competitor information | background, external environment, strategy |

Usually a viable topic needs:
- One core material type.
- One or two supporting material types.
- One background material type.

## Cross-Selection Rules

Professional directions may be multi-selected, but one must be the main direction.

The main direction controls:
- Topic wording.
- Primary theoretical framework.
- Chapter logic.
- Discipline mentor.

Secondary directions may support context or proposals, but must not create a second thesis.

Examples:
- Main direction management accounting + secondary strategic management: product profitability analysis can support product portfolio decisions.
- Main direction strategic management + secondary management accounting: product portfolio strategy may use profitability data as evidence.
- Main direction financial management + secondary AI/digitalization: AI is a tool for improving the finance process, not the thesis subject by itself.
- Main direction information systems/digitalization + secondary financial management: system adoption and workflow embedding become the main logic.

Material types may also be multi-selected. Identify:
- Core materials: decide whether the topic can stand.
- Supporting materials: explain causes and triangulate evidence.
- Background materials: support context and significance.

If the main direction and core materials do not match, stop and request correction before mentor-turn review.

## Real User Feedback Collection For Open-Source Iteration

When users test this skill, collect feedback in a structured and privacy-preserving way.

Ask for: program type, thesis type, anonymized industry/research-object type, stage reached, gate strictness, candidate fit, scoring clarity, mentor-turn usefulness, whether proposal skeleton helped advisor discussion, anonymized advisor feedback, and confusing parts.

Do not collect real company names without consent, confidential business data, personal identifiers, advisor names, or full school documents containing private information.

Useful iteration labels:
- `gate-too-strict`
- `gate-too-loose`
- `candidate-mismatch`
- `data-type-confusion`
- `mentor-feedback-helpful`
- `mentor-feedback-too-playful`
- `proposal-skeleton-useful`
- `advisor-feedback-integrated`
- `needs-school-template-support`

When summarizing feedback for open-source issues, anonymize it:

```markdown
Program type:
Thesis type:
Industry:
Research object type:
Main direction:
Available materials:
Stage reached:
What worked:
What failed:
Suggested improvement:
Privacy notes:
```

Prefer collecting concrete failure cases over praise. The most valuable feedback is where the skill stopped incorrectly, recommended an unrealistic topic, or failed to explain why a topic was rejected.
