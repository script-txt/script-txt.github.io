---
title: Categories
nav_order: 4
---
<index>
  <ul>
  {% for category in site.categories %}
    <a href="{{ post.url }}" style="text-decoration:none; color: light-dark(#000, #fff);"><li style="list-style:none; display: block;/*border: 1px solid light-dark(#000, #fff); border-radius: 1rem; padding-top: 0; margin-top: 0; padding-left: 1rem; padding-right: 1rem;*/">
      <h2 id="{{ category | slugify }}" style="text-decoration:none;">{{ site.categories }}</h2>
      {{ post.title }}
    </li></a>
  {% endfor %}
  </ul>
</index>
