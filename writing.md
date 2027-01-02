---
title: "Writing and vlogs"
layout: default
permalink: /writing.html
---

<p><a class="site-name" href="{{ '/' | relative_url }}">Rushabh Agarwal</a></p>

## Writing and vlogs

{% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% assign older_count = 0 %}
<div class="writing">
{%- for y in years -%}
{%- assign n = y.name | plus: 0 -%}
{%- if n >= 2025 %}
<h3>{{ y.name }}</h3>
<ul class="post-list">
{%- for post in y.items %}
<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{%- endfor %}
</ul>
{%- else -%}
{%- assign older_count = older_count | plus: y.size -%}
{%- endif -%}
{%- endfor %}
<h3>Notes and vlogs</h3>
<ul class="post-list">
{%- for e in site.data.writing_extras %}
<li><a href="{{ e.url | relative_url }}">{{ e.title }}</a></li>
{%- endfor %}
</ul>
<details>
<summary>Older writing ({{ older_count }})</summary>
<ul class="post-list">
{%- for post in site.posts -%}
{%- assign n = post.date | date: "%Y" | plus: 0 -%}
{%- if n < 2025 %}
<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <span class="post-list-date">{{ post.date | date: "%Y" }}</span></li>
{%- endif -%}
{%- endfor %}
</ul>
</details>
</div>
