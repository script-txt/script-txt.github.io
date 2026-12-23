---
title: Index
nav_order: 1
---
Cette documentation présente l'installation et l'utilisation du projet. Le projet fournit une bibliothèque simple, sans dépendance.
Un environnement récent et un éditeur de texte suffisent.

<ul>
{% for post in site.posts | sort: "date" | reverse %}
<a href="{{ post.url }}" style="text-decoration:none; display: block;">
<li style="list-style:none; display: block;"><h2>{{ post.title }}</h2>
{{ post.excerpt | truncatewords: 30 }}
</a>
</li>
{% endfor %}
</ul>
