---
title: Data test
categories: Test
tags: Data
nav_order: 40
---

This is a `Jekyll data` test.

{% for item in site.data.test %}
## The item key has value {{ item.key }}
Ending
{% endfor %}

The end

{% for item in site.data.test %}
| Name | Key | Other key |
| --- | --- | --- |
| {% for item in site.data.test %}{{ item.name }}{% endfor %} | {% for item in site.data.test %}{{ item.key }}{% endfor %}  | {% for item in site.data.test %}{{ item.other_key }}{% endfor %} }} |
