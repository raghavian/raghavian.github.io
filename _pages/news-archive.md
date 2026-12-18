---
layout: archive
title: "News Archive"
permalink: /news-archive/
author_profile: true
---

Older news updates. See the latest on the [home page](/#news).

{% comment %}
The items live in _pages/about.md, between <!--news-archive and news-archive-->.
Edit them there; this page only extracts and renders them.
{% endcomment %}
{% assign home = site.pages | where: "url", "/" | first %}
{% assign archived = home.content | split: "<!--news-archive" | last | split: "news-archive-->" | first %}
{{ archived | markdownify }}
