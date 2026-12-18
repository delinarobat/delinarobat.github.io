---
layout: page
title: Design
permalink: /design/
description: A selection of graphic, urban, architectural, and engineering design work.
nav: true
nav_order: 7
horizontal: false
---

Design is a way for me to communicate ideas, tell stories, and shape how people experience information and spaces. Over time, I have learned different tools and explored how to use them across a range of projects and collaborations.

<div class="projects">

  <h2 class="category">Urban / Architecture / Engineering Design</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign built_environment_design = site.design | where: "category", "Urban-Architecture-Engineering" | sort: "importance" %}
    {% for project in built_environment_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

  <h2 class="category">Graphic Design Works</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign graphic_design = site.design | where: "category", "Graphic" | sort: "importance" %}
    {% for project in graphic_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

  <h2 class="category">Urban Design Works</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign urban_design = site.design | where: "category", "Urban" | sort: "importance" %}
    {% for project in urban_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

</div>
