---
title: Categories
nav_order: 4
categories: Pages
tags: Meta
---
To be defined

### Loop 1
{% for post in site.posts | group-by: "categories" %}
{% for category in post.categories %}
## {{ category }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
{% endfor %}

### Loop 2
{{ site.pages | map: "categories" }}
