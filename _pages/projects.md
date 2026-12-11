---
layout: page
title: Projects
permalink: /projects/
description:  
nav: true
nav_order: 3
---

<!-- pages/projects.md -->
<div class="projects">

{% assign sorted_projects = site.projects | sort: "importance" %}
<ul style="list-style-type: none; padding-left: 0; margin-top: 1rem;">
{% for project in sorted_projects %}
  <li class="project-row">
    {% if project.thumbnail %}
    <a href="{{ project.url | relative_url }}" class="project-thumb">
      <img src="{{ project.thumbnail | relative_url }}" alt="{{ project.title }}" loading="lazy">
    </a>
    {% endif %}
    <div class="project-text">
      <h3 style="margin-bottom: 0.2rem;">
        <a href="{{ project.url | relative_url }}">{{ project.title }}</a>
        {% if project.github %}
        <a href="https://github.com/{{ project.github }}" target="_blank" title="View repository" style="font-size: 1.1rem; margin-left: 0.5rem; color: var(--global-theme-color);">
          <i class="fa-brands fa-github"></i>
        </a>
        {% endif %}
      </h3>
      <p style="margin-top: 0; color: var(--global-text-color-light);">{{ project.description }}</p>
    </div>
  </li>
{% endfor %}
</ul>

<style>
  .project-row { display: flex; align-items: center; gap: 1.25rem; margin-bottom: 1.75rem; }
  .project-thumb { flex: 0 0 180px; }
  .project-thumb img { width: 180px; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 6px; display: block; }
  .project-text { flex: 1; min-width: 0; }
  @media (max-width: 576px) {
    .project-row { flex-direction: column; align-items: flex-start; }
    .project-thumb, .project-thumb img { width: 100%; flex-basis: auto; }
  }
</style>

</div>

<h2 class="publication-heading">Publications</h2>
<div class="publications">
{% bibliography %}
</div>
