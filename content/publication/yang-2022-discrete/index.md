---
title: Discrete Approximate Information States in Partially Observable Environments
subtitle: ''
summary: ''
authors:
  - Lujie Yang
  - Kaiqing Zhang
  - Alexandre Amice
  - Yunzhu Li
  - Russ Tedrake
tags: []
categories: []
date: '2022-01-01'
lastmod: 2023-02-15 15:46:57-05:00
featured: false
draft: false
image:
  caption: ''
  focal_point: ''
  preview_only: false
projects: []
publishDate: '2023-02-15T20:46:57.132490Z'
publication_types:
  - paper-conference
abstract: The notion of approximate information states (AIS) was introduced in (Subramanian 2020) as a methodology for learning task-relevant state representations for control in partially observable systems. They proposed particular learning objectives which attempt to reconstruct the cost and next state and provide a bound on the suboptimality of the closed-loop performance, but it is unclear whether these bounds are tight or actually lead to good performance in practice.  Here we study this methodology by examining the special case of discrete approximate information states (DAIS). In this setting, we can solve for the globally optimal policy using value iteration for the DAIS model, allowing us to disambiguate the performance of the AIS objective from the policy search. Going further, for small problems with finite information states, we reformulate the DAIS learning problem as a novel mixed-integer program (MIP) and solve it to its global optimum; in the infinite information states
  case, we introduce clustering-based and end-to-end gradient-based optimization methods for minimizing the DAIS construction loss. We study DAIS in three partially observable environments and find that the AIS objective offers relatively loose bounds for guaranteeing monotonic performance improvement and is sufficient but not necessary for implementing optimal controllers. DAIS may even prove useful in practice by itself or as part of mixed discrete- and continuous-state representations, due to its ability to represent logical state, to its potential interpretability, and to the availability of these stronger algorithms.
publication: 2022 American Control Conference (ACC), 1406–1413
pages: 1406–1413
scholar_url: https://scholar.google.com/citations?view_op=view_citation&hl=en&user=eYY2nMYAAAAJ&citation_for_view=eYY2nMYAAAAJ:9yKSN-GCB0IC
---
