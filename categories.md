---
title: Categories
nav_order: 4
categories: Pages
tags: Meta
---
To be defined

### Loop 1
{% for post in site.posts | sort: categories %}
{% for category in post.categories %}
## {{ category }}
{{ post.title }}, [via]({{ post.url }})
{% endfor %}
{% endfor %}

### Loop 2
{% for category in site.categories %}
{% capture category_name %}{{ category | first }}{% endcapture %}
## {{ category_name }}
{% for post in site.categories[category_name] %}
{{ post.title }}, [via]({{ post.url }})
{% endfor %}
{% endfor %}
