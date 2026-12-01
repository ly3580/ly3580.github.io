---
title: "CURVE: Learning Causality-Inspired Invariant Representations for Robust Scene Understanding via Uncertainty-Guided Regularization"
collection: publications
header:
  teaser: publications/curve-methodology.webp
figure_alt: "CURVE framework (Figure 2): uncertainty-aware causal intervention and differentiable pruning produce a sparse scene graph for risk prediction."
summary: "CURVE uses causal adjustment and uncertainty to identify which scene-graph relationships hold up when driving conditions change."
category: conferences
permalink: /publication/2026-01-29-paper-title-curve
excerpt: 'Out-of-Distribution Generalization, Robust Representation Learning, Uncertainty-Aware Learning, Scene Graphs, Autonomous Driving.'
date: 2026-01-29
venue: 'International Conference on Machine Learning (ICML)'
paperurl: 'https://doi.org/10.48550/arXiv.2601.20355'
codeurl: 'https://github.com/ly3580/CURVE'
citation: 'Yue Liang, Jiatong Du, Ziyi Yang, Yanjun Huang and Hong Chen. (2026). CURVE: Learning Causality-Inspired Invariant Representations for Robust Scene Understanding via Uncertainty-Guided Regularization.'
---
Scene graphs provide structured abstractions for scene understanding, yet they often overfit to spurious correlations, severely hindering out-of-distribution generalization. To address this limitation, we propose CURVE, a causality-inspired framework that integrates variational uncertainty modeling with uncertainty-guided structural regularization to suppress high-variance, environment-specific relations. Specifically, we apply prototype-conditioned debiasing to disentangle invariant interaction dynamics from environment-dependent variations, promoting a sparse and domain-stable topology. Empirically, we evaluate CURVE in zero-shot transfer and low-data sim-to-real adaptation, verifying its ability to learn domain-stable sparse topologies and provide reliable uncertainty estimates to support risk prediction under distribution shifts.
