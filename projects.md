---
layout: default
title: Projects
permalink: /projects/
style: portfolio
banner: /assets/images/home/projects-banner.jpg
tagline: Selected projects
---
# Projects

{% if site.projects and site.projects.size > 0 %}
{% assign items = site.projects | sort: "order" %}
{% for project in items %}
## [{{ project.title }}]({{ project.url | relative_url }})
{{ project.summary }}
{% endfor %}
{% else %}
Projects coming soon.
{% endif %}
