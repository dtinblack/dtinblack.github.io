---
layout: page
title: Archive
permalink: /archive/
---

A chronological record of articles published in Thinking Out Aloud.

{% assign postsByYear = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

{% for year in postsByYear %}

## {{ year.name }}

<ul class="archive-list">
{% for post in year.items %}
  <li>
    <span class="archive-date">{{ post.date | date: "%B" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>

{% endfor %}
