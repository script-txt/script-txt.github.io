---
title: Categories
nav_order: 4
categories: Pages
tags: Categories
---
To be defined

{% for post in site.posts %}
## {{ post.categories | sort: "categories" }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
