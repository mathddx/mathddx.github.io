---
title: "Pages"
permalink: /page-archive/
layout: archive
author_profile: true
---

{% assign minhas_paginas = site.pages | where_exp: "p", "p.title != nil" | sort: "title" %}
<ul>
  {% for p in minhas_paginas %}
    {% unless p.url contains "/assets/" or p.url == "/404.html" %}
      <li><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>
    {% endunless %}
  {% endfor %}
</ul>
