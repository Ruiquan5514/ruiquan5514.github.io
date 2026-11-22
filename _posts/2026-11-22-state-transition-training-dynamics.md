---
layout: post
title: Training Dynamics of Large State-Transition Models
index_summary: "We study how a model learns to predict the next token when the embedding dimension is smaller than the vocabulary size."
categories: [deep-learning]
short_authors: Y. M. Choi, F. Wang, and R. Huang
video: /assets/video/state-transition-training-dynamics.mp4
video_poster: /assets/video/state-transition-training-dynamics.jpg
---

_Yee Man Choi, Fengchi Wang, and Ruiquan Huang_ · [Read the Full Paper]({{ '/assets/pdf/state-transition-training-dynamics.pdf' | relative_url }})

<div class="row">
  <div class="col-12 col-md-6">
    <p>Suppose a language model sees just one token and has to predict the next. How much can it learn if it represents each token with a short vector?</p>
    <p><strong>TL;DR.</strong> For a class of transition probabilities with low-rank structure, we show that training separate input and output embeddings from scratch can close more than seven-eighths of the gap in prediction loss between uniform guessing and the best possible predictor. With high probability, that gain persists throughout the final stretch of training, even when the embedding dimension grows only as the square root of the vocabulary size.</p>
  </div>
  <div class="col-12 col-md-6 mb-3">
    {% include blog_video.liquid post=page %}
  </div>
</div>
