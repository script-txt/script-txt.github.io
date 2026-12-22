---
title: Categories
nav_order: 4
categories: Pages
tags: Meta
---
To be defined

### Loop 1
{% for post in site.posts %}
{% for category in post.categories %}
## {{ category | group-by: "categories" }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
{% endfor %}
