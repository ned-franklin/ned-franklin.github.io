---
layout: default
title: Projects
permalink: /projects/
---
# Projects

{% assign items = site.projects | sort: "order" %}
{% for project in items %}
## [{{ project.title }}]({{ project.url | relative_url }})
{{ project.summary }}
{% endfor %}
