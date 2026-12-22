---
title: Categories
nav_order: 4
categories: Pages
tags: Categories
---
To be defined

{% for category in site.posts.categories %}
## {{ category }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
