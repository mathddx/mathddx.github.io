---
title: "Collections"
layout: archive
permalink: /collection-archive/
author_profile: true
---

{% for collection in site.collections %}
{% unless collection.output == false %}
<h2 id="{{ collection.label | slugify }}" class="archive__subtitle">{{ collection.label | capitalize }}</h2>
{% assign docs_por_ano = collection.docs | group_by_exp: "item", "item.date | date: '%Y'" | sort: "name" | reverse %}
{% for ano in docs_por_ano %}
<section id="{{ collection.label | slugify }}-{{ ano.name }}" class="taxonomy__section">
<h3 class="archive__subtitle">{{ ano.name }}</h3>
<div class="entries-list">
{% for post in ano.items %}
{% include archive-single.html %}
{% endfor %}
</div>
</section>
{% endfor %}
{% endunless %}
{% endfor %}
