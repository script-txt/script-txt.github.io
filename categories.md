---
title: Categories
nav_order: 4
categories: Pages
tags: Categories
---
To be defined

{% for category in posts.categories %}
## {{ category | group-by: "categories" }}
[{{ post.title }}]({{ post.url }})
{% endfor %}

{% for category in pages.categories %}
## {{ category | group-by: "categories" }}
[{{ page.title }}]({{ page.url }})
{% endfor %}
