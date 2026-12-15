---
layout: page
title: Subjects
permalink: /subjects/
---

The subjects explored in Thinking Out Aloud.

{% assign categories = site.categories | sort %}

{% for category in categories %}

## {{ category[0] }}

{% for post in category[1] %}

- [{{ post.title }}]({{ post.url | relative_url }})  
  <span class="subject-date">{{ post.date | date: "%d %B %Y" }}</span>

{% endfor %}

{% endfor %}
