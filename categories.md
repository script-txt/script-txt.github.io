---
title: Categories
nav_order: 4
categories: Pages
tags: Meta
---

{% for category in site.categories %}
{% capture category_name %}{{ category | first }}{% endcapture %}
## {{ category_name }}
{% for post in site.categories[category_name] %}
{{ post.title }}, [via]({{ post.url }})
{% endfor %}
{% endfor %}
