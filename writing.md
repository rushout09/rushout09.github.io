---
title: "Writing"
layout: default
permalink: /writing.html
---

<p><a class="site-name" href="{{ '/' | relative_url }}">Rushabh Agarwal</a></p>

## Writing

<ul class="post-list">
  {% assign notes_shown = false %}
  {% for post in site.posts %}
    {% assign post_day = post.date | date: "%Y%m%d" %}
    {% if notes_shown == false and post_day < "20261202" %}
    <li><a href="{{ '/books/the-greatest-salesman-in-the-world.html' | relative_url }}">The Greatest Salesman in the World: my notes</a> <span class="post-list-date">Dec 2026</span></li>
    <li><a href="{{ '/notes/acquired-lockheed-martin.html' | relative_url }}">Acquired, Lockheed Martin: my notes</a> <span class="post-list-date">Dec 2026</span></li>
    {% assign notes_shown = true %}
    {% endif %}
    <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <span class="post-list-date">{{ post.date | date: "%b %Y" }}</span></li>
  {% endfor %}
</ul>
