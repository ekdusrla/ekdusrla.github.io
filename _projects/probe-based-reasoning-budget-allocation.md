---
layout: page
title: Probe-Based Reasoning Budget Allocation for Large Language Models
category: Course Projects
research_area: Large Language Models, Efficient Reasoning
research_period: Sep. 2026 – Present
status: Ongoing
selected: true
summary: Exploring lightweight approaches to dynamic reasoning budget allocation in large language models.
github_url: https://github.com/ekdusrla/pab-pika
---

- **Research area:** {{ page.research_area }}
- **Research period:** {{ page.research_period }}
- [GitHub]({{ page.github_url }})

## Overview

This project investigates efficient reasoning budget allocation in large language models by extending the Plan-and-Budget framework. It explores lightweight alternatives to repeated LLM calls while preserving reasoning performance.

## Research Questions

- Can hidden-state representations capture subtask complexity?
- Can linear probes replace additional LLM calls for reasoning budget estimation?
- How does probe-based budget allocation affect accuracy, token consumption, and inference latency?

## Methodology

- Analyze computational overhead in the original Plan-and-Budget framework.
- Extract hidden-state representations from the planner model.
- Train linear probes to estimate subtask-level reasoning budgets.
- Compare LLM-based and probe-based budget allocation strategies.
- Evaluate reasoning accuracy, token consumption, and inference latency.

## Key Findings

- In a team MATH-500 baseline run using a 70B Llama planner, the PaB variant scored 86.6% versus 88.8% for vanilla. Solver output tokens fell by about 30%, while total recorded tokens across planning and solving rose by at least 70.8%. This was a variant experiment with a different planner from the original paper. [Baseline analysis](https://github.com/ekdusrla/pab-pika/blob/main/shared_reports/llama_qwq/math500_final_analysis.md)
- In the separate QwQ-32B MATH-500 comparison, replacing the second planner call with a hidden-state Ridge probe matched PaB at 87.8% accuracy (vanilla: 86.0%). Per problem, average planning tokens fell from 2,628 to 983 and planning time fell from 15.9 to 7.8 seconds. Reported combined planning and solving time rose from 279.2 to 288.8 seconds. [Probe-budget benchmark](https://github.com/ekdusrla/pab-pika/blob/main/experiments/probe_budget/README.md)
- These results come from the reported MATH-500 setups. Generalization across tasks and deployment-level end-to-end latency still require validation. [Evaluation protocol](https://github.com/ekdusrla/pab-pika/blob/main/shared_reports/linear_probe/solver_y3_500_v1/REPORT.ko.md)
