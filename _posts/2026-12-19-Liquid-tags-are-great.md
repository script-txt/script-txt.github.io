---
title: Liquid tags are great
categories: Notes
tags: Jekyll Liquid
---

Testing `Rouge` linting on this solution to listing Jekyll site categories with `Liquid`:

:::liquid
{% for category in site.categories %}
{% capture category_name %}{{ category | first }}{% endcapture %}
## {{ category_name }}
{% for post in site.categories[category_name] %}
{{ post.title }}, [via]({{ post.url }})
{% endfor %}
{% endfor %}
:::

- WebJeda (2016) Three simple steps to setup Jekyll categories and tags, Jekyll, WebJeda, [via](https://blog.webjeda.com/jekyll-categories)
