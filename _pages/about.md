---
permalink: /
title: "About me"
excerpt: "AAA"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a PhD candidate at the Shanghai Research Institute for Intelligent Autonomous Systems,
Tongji University, supervised by Prof. Yanjun Huang (Yangtze River Scholar).

My research focuses on causality-inspired representation learning and knowledge transfer
across embodied systems. Taking causality as a guiding principle, I study cross-embodiment
transfer from autonomous driving to robotics, with particular attention to end-to-end
learning, domain-invariant abstractions, and robustness under distribution shifts.

## Select Publications

<ul>
{% for permalink in site.data.featured_publications %}
{% assign paper = site.publications | where: "permalink", permalink | first %}
<li><a href="{{ paper.url | relative_url }}">{{ paper.title }}</a><br><em>{{ paper.venue }}</em></li>
{% endfor %}
</ul>

[All publications]({{ '/publications/' | relative_url }})
