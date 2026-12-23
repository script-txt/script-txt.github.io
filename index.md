---
title: Index
nav_order: 1
---
Cette documentation présente l'installation et l'utilisation du projet. Le projet fournit une bibliothèque simple, sans dépendance.
Un environnement récent et un éditeur de texte suffisent.

{% for post in site.posts | sort: "date" | reverse %}
<a href="{{ post.url }}" style="text-decoration:none; display: block;">
## {{ post.title }}
{{ post.excerpt | truncatewords: 30 }}
{% endfor %}

