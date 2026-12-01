---
layout: page
title: Shortcut Learning Dynamics in Neural Networks
category: Course Projects
research_area: Explainable AI, Model Reliability, Computer Vision
research_period: Oct. 2026 – Present
status: Ongoing
selected: true
summary: Investigating the learning dynamics of core and spurious features in neural networks.
github_url: https://github.com/ekdusrla/shortcut-learning-dynamics
---

- **Research area:** {{ page.research_area }}
- **Research period:** {{ page.research_period }}
- [GitHub]({{ page.github_url }})

## Overview

This project investigates how neural networks learn and rely on core and spurious features throughout training, focusing on the temporal dynamics of shortcut learning.

## Research Questions

- Does reliance on shortcut features decrease as training progresses?
- Does stronger spurious correlation delay the learning or utilization of core features?

## Methodology

- Conduct controlled experiments using Colored MNIST and Waterbirds with varying levels of spurious correlation.
- Compare feature learning dynamics across VGG11-BN and ResNet18 architectures.
- Track core and spurious feature representations throughout training using epoch-wise linear probing.
- Analyze model behavior through Grad-CAM, counterfactual interventions, and prediction flip rates.
- Investigate the effects of dynamically changing spurious correlations on model robustness and core feature utilization.

## Key Findings

- Shortcut reliance generally decreased during training on Colored MNIST, while Waterbirds exhibited more complex learning dynamics.
- The emergence of core feature representations did not necessarily coincide with their robust utilization in model predictions.
- Stronger spurious correlations delayed robust core feature utilization under several experimental conditions.
- Dynamic correlation schedules improved robustness in the evaluated Colored MNIST setting.
