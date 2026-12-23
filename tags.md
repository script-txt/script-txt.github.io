---
title: Tags
nav_order: 5
categories: Pages
tags: Meta
---

{% for tag in site.tags %}
{% capture tag_name %}{{ tag | first }}{% endcapture %}
## {{ tag_name }}
{% for post in site.tags[tag_name] %}
{{ post.title }}, [via]({{ post.url }})
{% endfor %}
{% endfor %}
