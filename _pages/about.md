---
permalink: /
title: "Son Yazılar"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}
