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
  <li class="archive-entry">
    <span class="archive-date">{{ post.date | date: "%B" }}</span>
    <a class="archive-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>

<!-- old html that wasn't putting the second line below the first one

<ul class="archive-list">
{% for post in year.items %}
  <li>
    <span class="archive-date">{{ post.date | date: "%B" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>

-->

{% endfor %}
