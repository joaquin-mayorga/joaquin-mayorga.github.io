---
layout: archive
title: "Notes"
permalink: /notes/
---

AI-free writing / Escritura libre de IA. 

{% assign notes_sorted = site.notes | sort: "last_modified_at", "first" | reverse %}
{% for post in notes_sorted %}
  {% include archive-single.html type="list" %}
{% endfor %}
