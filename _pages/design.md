---
layout: page
title: Design
permalink: /design/
description: A selection of graphic, urban, architectural, and engineering design work.
nav: true
nav_order: 7
horizontal: false
---

For me, design is a way of communicating ideas. It's a tool that helps me turn thoughts, concepts, and intentions into something visual and tangible. I believe that almost anything can be a medium for expression, and that's why I've always been curious to explore different design tools and approaches.

Over time, I've learned and experimented with a variety of tools, applying them across different projects, collaborations, and creative experiences. This portfolio brings together some of that work, reflecting the different ways I've explored visual communication and design.

<p style="text-align: center; color: var(--global-theme-color); font-weight: 500; margin: 1.5rem 0 2rem;">Figma is where I do all my graphic design work. Why? Because, well, why not? You can do just about anything with Figma!</p>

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

</div>
