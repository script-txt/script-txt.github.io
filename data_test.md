---
title: Data test
categories: Test
tags: Data
nav_order: 40
---
# This is a data test

{% for item in site.data.test.object %}
## {{ item.key }} has value {{ item.value }}
Ending
{% endfor %}

The end
