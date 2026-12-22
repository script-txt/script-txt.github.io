---
title: Catégories
nav_order: 4
categories: Pages
tags: Categories
---
To be defined

{% for post in site.posts | where: "type", mini limit:1 %}
## {{ post.categories | sort: "categories" }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
