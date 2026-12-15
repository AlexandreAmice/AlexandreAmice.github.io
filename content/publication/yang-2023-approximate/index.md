---
title: Approximate Optimal Controller Synthesis for Cart-Poles and Quadrotors via Sums-of-Squares
subtitle: ''
summary: ''
authors:
  - Lujie Yang
  - Hongkai Dai
  - Alexandre Amice
  - Russ Tedrake
tags: []
categories: []
date: '2023-09-01'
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
  - article-journal
abstract: Sums-of-squares (SOS) optimization is a promising tool to synthesize certifiable controllers for nonlinear dynamical systems. Building upon prior works, we demonstrate that SOS can synthesize dynamic controllers with bounded suboptimal performance for various underactuated robotic systems by finding good approximations of the value function. We summarize a unified SOS framework to synthesize both under- and over-approximations of the value function for continuous-time, control-affine systems, use these approximations to generate approximate optimal controllers, and perform regional analysis on the closed-loop system driven by these controllers. We then extend the formulation to handle hybrid systems with contacts. We demonstrate that our method can generate tight under- and over-approximations of the value function with low-degree polynomials, which are used to provide stabilizing controllers for continuous time systems including the inverted pendulum, the cart-pole, and the quadrotor
  as well as a hybrid system, the planar pusher. To the best of our knowledge, this is the first time that a SOS-based time-invariant controller can swing up and stabilize a cart-pole, and push the planar slider to the desired pose. Videos at https://youtu.be/QQRpPNPeyg; demo code at https://deepnote.com/workspace/lujieyang/project/hjb-sos.
publication: IEEE Robotics and Automation Letters, 8(11), 7376–7383
links:
  - type: pdf
    url: Yang23a.pdf
volume: '8'
number: '11'
pages: 7376–7383
scholar_url: https://scholar.google.com/citations?view_op=view_citation&hl=en&user=eYY2nMYAAAAJ&citation_for_view=eYY2nMYAAAAJ:Y0pCki6q_DkC
hugoblox:
  ids:
    doi: 10.1109/LRA.2023.3315228
---
