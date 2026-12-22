---
title: Catégories
nav_order: 2
categories: Pages
tags:
---

<index>
  <ul>
  {% for post in site.posts | sort: "categories" %}
    <a href="{{ post.url }}" style="text-decoration:none; color: light-dark(#000, #fff);"><li style="list-style:none; display: block;/*border: 1px solid light-dark(#000, #fff); border-radius: 1rem; padding-top: 0; margin-top: 0; padding-left: 1rem; padding-right: 1rem;*/">
      <h2 id="{{ post.categories | slugify }}" style="text-decoration:none;">{{ post.categories }}</h2>
      {{ post.title }}
    </li></a>
  {% endfor %}
  </ul>
</index>
