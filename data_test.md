---
title: Data test
categories: Test
tags: Data
nav_order: 40
---
# This is a data test

{% for item in site.data.test %}
## The item key has value {{ item.key }}
Ending
{% endfor %}

The end

{% for item in site.data.test %}
| Name | Key | Other key |
| --- | --- | --- |
| {{ item.name }} | {{ item.key }} | {{ item.other_key }} |
{% endfor %}
