---
title: Categories
nav_order: 4
categories: Pages
tags: Meta
---
To be defined

### Loop 1
{% for post in site.posts %}
{% for category in post.categories | sort: "categories" %}
## {{ category }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
{% endfor %}

### Loop 2
{% for category in site.categories %}
{% for post.categories | where: "category" %}
## {{ category }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
{% endfor %}
