---
layout: post
title: "Breaking the Computational Barrier: Provably Efficient Actor-Critic for Low-Rank MDPs"
index_summary: "As a first step toward connecting RL theory with practice, we ask how much experience and computation an actor-critic algorithm needs to learn a good policy."
categories: [reinforcement-learning]
short_authors: R. Huang, D. Li, Y. Liang, and J. Yang
video: /assets/video/opt-ac-low-rank-mdps.mp4
video_poster: /assets/video/opt-ac-low-rank-mdps.jpg
---

_Ruiquan Huang, Donghao Li, Yingbin Liang, and Jing Yang_ · [Read the Full Paper](https://arxiv.org/abs/2605.01242)

<div class="row">
  <div class="col-12 col-md-6">
    <p>An agent might need only a few trials to learn what to do, yet spend hours planning between trials. Can it learn a good policy while keeping both costs low?</p>
    <p><strong>TL;DR.</strong> Our algorithm, Opt-AC, gives an exploration bonus to actions whose outcomes are still uncertain. The critic estimates how well each action would work under the current policy, and the actor shifts probability toward actions with higher estimates. For low-rank Markov decision processes, we show that these updates learn a near-optimal policy with a polynomial number of interactions and polynomial computation when the underlying supervised learning problems can be solved efficiently.</p>
  </div>
  <div class="col-12 col-md-6 mb-3">
    {% include blog_video.liquid post=page %}
  </div>
</div>
