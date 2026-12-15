---
layout: archive
title: "Sitemap"
sitemap: false
permalink: /sitemap/
author_profile: true
---

## Homepage

{% for link in site.data.navigation.main %}
- [{{ link.title }}]({{ link.url | relative_url }})
{% endfor %}

## Pages

{% assign pages = site.html_pages | where_exp: 'item', 'item.sitemap != false' | sort: 'title' %}
{% for item in pages %}
- [{{ item.title }}]({{ item.url | relative_url }})
{% endfor %}

[XML sitemap]({{ '/sitemap.xml' | relative_url }})
