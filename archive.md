---
layout: page
title: Archive
permalink: /archive/
---
{% assign years = site.posts | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for year in years %}
## {{ year.name }}
{% for post in year.items %}
- [{{ post.title }}]({{ post.url | relative_url }}) · {{ post.date | date: "%b %-d" }}
{% endfor %}
{% endfor %}
