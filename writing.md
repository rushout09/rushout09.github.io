---
title: "Writing and vlogs"
layout: default
permalink: /writing.html
---

<p><a class="site-name" href="{{ '/' | relative_url }}">Rushabh Agarwal</a></p>

## Writing and vlogs

{% assign extras = site.data.writing_extras %}
{% assign shown = 0 %}
<ul class="post-list">
  {% for post in site.posts %}
    {% assign post_day = post.date | date: "%Y%m%d" %}
    {% for e in extras offset: shown %}
      {% if e.day >= post_day %}
    <li><a href="{{ e.url | relative_url }}">{{ e.title }}</a> <span class="post-list-date">{{ e.label }}</span></li>
        {% assign shown = shown | plus: 1 %}
      {% else %}
        {% break %}
      {% endif %}
    {% endfor %}
    <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <span class="post-list-date">{{ post.date | date: "%b %Y" }}</span></li>
  {% endfor %}
  {% for e in extras offset: shown %}
    <li><a href="{{ e.url | relative_url }}">{{ e.title }}</a> <span class="post-list-date">{{ e.label }}</span></li>
  {% endfor %}
</ul>
