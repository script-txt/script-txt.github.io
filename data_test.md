# This is a data test

{% for item in site.data.test.object %}
## {{ item.key }} has value {{ item.value }}
Ending
{% endfor %}

The end
