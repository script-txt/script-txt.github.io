---
title: Index
nav_order: 1
---
Cette documentation présente l'installation et l'utilisation du projet.
<b>Présentation.</b> Le projet fournit une bibliothèque simple, sans dépendance.
Un environnement récent et un éditeur de texte suffisent.
<index>
  <ul>
  {% for post in site.posts | sort: "date" | reverse %}
    <div class="card"><a href="{{ post.url }}" style="text-decoration:none; color: light-dark(#000, #fff);"><li style="list-style:none; display: block;/*border: 1px solid light-dark(#000, #fff); border-radius: 1rem; padding-top: 0; margin-top: 0; padding-left: 1rem; padding-right: 1rem;*/">
      <h2 id="{{ post.title | slugify }}" style="text-decoration:none;">{{ post.title }}</h2>
      {{ post.excerpt }} {{ " (...)" }}
    </li></a>
    </div>
  {% endfor %}
  </ul>
</index>
