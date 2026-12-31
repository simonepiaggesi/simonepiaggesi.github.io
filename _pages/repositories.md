---
layout: page
permalink: /repositories/
title: Software
description: "Selected open-source libraries accompanying my publications."
nav: true
published: true
nav_order: 3
---

{% if site.data.repositories.github_repos %}

<link rel="stylesheet" href="{{ '/assets/css/repositories.css' | relative_url }}">

{% for section in site.data.repositories.sections %}
  {% assign section_repos = site.data.repositories.github_repos | where: 'section', section.id %}
  <section class="repository-section" aria-labelledby="repository-section-{{ section.id | escape }}">
    <h2 id="repository-section-{{ section.id | escape }}">{{ section.title | escape }}</h2>
    <div class="repository-grid">
      {% for repo in section_repos %}
        {% assign fallback_name = repo.name | split: '/' | last %}
        {% assign display_name = repo.display_name | default: '' | strip | default: fallback_name %}
        {% assign conference = repo.conference | default: '' | strip %}
        <article class="repository-card">
          <h3 class="repository-card-title">
            <a class="repository-card-link" href="https://github.com/{{ repo.name | escape }}">
              <svg class="repository-card-icon" viewBox="0 0 16 16" width="18" height="18" fill="currentColor" aria-hidden="true" focusable="false">
                <path d="M2 2.5A2.5 2.5 0 0 1 4.5 0h8.75a.75.75 0 0 1 .75.75v12.5a.75.75 0 0 1-.75.75H10v1.25a.25.25 0 0 1-.4.2L7.5 13.875 5.4 15.45a.25.25 0 0 1-.4-.2V14h-.5A2.5 2.5 0 0 1 2 11.5Zm10.5-1h-8a1 1 0 0 0-1 1v6.708A2.49 2.49 0 0 1 4.5 9h8ZM5 12.5V11h-.5a1 1 0 0 0 0 2H5Zm7.5-2H10v2h2.5Z" />
              </svg>
              <span>{{ display_name | escape }}</span>
            </a>
          </h3>
          {% if repo.description != empty %}
            <div class="repository-card-description">{{ repo.description | markdownify }}</div>
          {% endif %}
          {% if conference != empty %}
            <p class="repository-card-conference">{{ conference | escape }}</p>
          {% endif %}
        </article>
      {% endfor %}
    </div>
  </section>
{% endfor %}
{% endif %}

## Graphs

coming soon..
