---
title: Liquid tags are great
categories: Notes
tags: Code Liquid Jekyll
---

There is logic with `Liquid`, but sometimes you just need a little help.

I did not feel the need for the extra category selection step below:

{% raw %}
```liquid
{% for category in site.categories %}
{% capture category_name %}{{ category | first }}{% endcapture %}
## {{ category_name }}
{% for post in site.categories[category_name] %}
{{ post.title }}, [via]({{ post.url }})
{% endfor %}
{% endfor %}
```
{% endraw %}

So thanks to [WebJeda](https://blog.webjeda.com) for the tip!

- WebJeda (2016) Three simple steps to setup Jekyll categories and tags, Jekyll, WebJeda, [via](https://blog.webjeda.com/jekyll-categories)
