---
title: Categories
nav_order: 4
categories: Pages
tags: Meta
---
To be defined

{% for post in site.posts %}
{% for category in post.categories | group-by: "categories" %}
## {{ post.categories}}
[{{ post.title }}]({{ post.url }})
{% endfor %}
{% endfor %}

### Site.categories
{{ site.categories }}

### Loop
{% for post in site.posts %}
{% for category in post.categories %}
{{ category }}
{% endfor %}
{% endfor %}

### Site.posts
{{ site.posts }}

### Where
TBD
