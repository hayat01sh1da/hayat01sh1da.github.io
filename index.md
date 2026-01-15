---
layout: base
title: Home
permalink: /
---

<section class="hero">
  <p class="eyebrow">Build • Learn • Share</p>
  <h1>Capturing experiments and notes from the journey.</h1>
  <p>I treat this space as a lab notebook for shipping side projects, reverse-engineering ideas, and collecting lessons that stick.</p>
  <div class="cta-group">
    <a class="button primary" href="#posts">Read the latest</a>
    <a class="button secondary" href="/about/">About this blog</a>
  </div>
</section>
<section id="posts">
  <p class="section-title">Latest Posts</p>
  <div class="post-grid">
    {% if site.posts.size > 0 %}
    {% for post in site.posts limit: 6 %}
    {% include post-card.html post=post %}
    {% endfor %}
    {% else %}
    <p>Posts will appear here as soon as you publish your first entry.</p>
    {% endif %}
  </div>
</section>
