---
layout: page
title: Shortcut Learning Dynamics in Neural Networks
category: Course Projects
research_area: Explainable AI, Model Reliability, Computer Vision
research_period: Oct. 2026 – Nov. 2026
status: Completed
selected: true
summary: Investigating the learning dynamics of core and spurious features in neural networks.
github_url: https://github.com/ekdusrla/shortcut-learning-dynamics
---

- **Research area:** {{ page.research_area }}
- **Research period:** {{ page.research_period }}
- **Project status:** {{ page.status }} · Team course research project

## Overview

This project investigates how neural networks learn and rely on core and spurious features throughout training, focusing on the temporal dynamics of shortcut learning.

## Research Questions

- Does reliance on shortcut features decrease as training progresses?
- Does stronger spurious correlation delay the learning or utilization of core features?

## Methodology

- The team conducted controlled experiments using Colored MNIST and Waterbirds.
- The team compared feature learning dynamics across VGG11-BN and ResNet18.
- The team analyzed model behavior using linear probing, Grad-CAM, and counterfactual interventions.
- The team investigated the effects of dynamically changing spurious correlations during training.

## Key Findings

- Shortcut reliance generally decreased during training on Colored MNIST, while Waterbirds exhibited more complex learning dynamics.
- The emergence of core feature representations did not necessarily coincide with their robust utilization in model predictions.
- Stronger spurious correlations delayed robust core feature utilization under several experimental conditions.
- Dynamic correlation schedules improved robustness in the evaluated Colored MNIST setting.

[View the project on GitHub]({{ page.github_url }})
