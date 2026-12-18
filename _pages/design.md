---
layout: page
title: Design
permalink: /design/
description: A selection of design work across professional, freelance, and personal projects.
nav: true
nav_order: 7
horizontal: false
---

Design is a way for me to communicate ideas, tell stories, and shape how people experience information and spaces. Over time, I have learned different tools and explored how to use them across a range of projects and collaborations.

<div class="projects">

  <h2 class="category">Part-time Design Work</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign part_time_design = site.design | where: "category", "Part-time" | sort: "importance" %}
    {% for project in part_time_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

  <h2 class="category">Freelance Projects</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign freelance_design = site.design | where: "category", "Freelance" | sort: "importance" %}
    {% for project in freelance_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

  <h2 class="category">Personal Projects</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign personal_design = site.design | where: "category", "Personal" | sort: "importance" %}
    {% for project in personal_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

</div>
