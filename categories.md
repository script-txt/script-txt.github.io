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

### Loop 1
{% for post in site.posts %}
{% for category in post.categories %}
{{ category | group-by: "categories" }}
{% endfor %}
{% endfor %}

### Loop 2
{% for category in site.categories %}
{{ category | group-by: "categories" }}
[{{ post.title }}]({{ post.url }})
{% endfor %}
