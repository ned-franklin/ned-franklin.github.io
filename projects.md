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
