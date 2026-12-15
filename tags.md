---
layout: page
title: Tags
permalink: /tags/
---

Explore articles through the ideas and themes that connect them.

{% assign sorted_tags = site.tags | sort %}

{% for tag in sorted_tags %}

## {{ tag[0] }}

<ul class="tag-article-list">
{% for post in tag[1] %}
  <li>
    <a href="{{ post.url | relative_url }}">
      {{ post.title }}
    </a>
    <span class="subject-date">
      — {{ post.date | date: "%d %B %Y" }}
    </span>
  </li>
{% endfor %}
</ul>

{% endfor %}
