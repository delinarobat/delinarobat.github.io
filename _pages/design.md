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
    <div class="col">
      <a href="/design/Steel%20Project/" style="display: block; color: inherit; text-decoration: none;">
        <div class="card h-100 hoverable" style="display: block !important; visibility: visible !important; opacity: 1 !important;">
          <figure style="display: block; margin: 0;">
            <img src="/assets/img/Design/Steel%20Project/sec.png" class="card-img-top" alt="3D structural model of the steel residential building" style="display: block; width: 100%; height: auto;">
          </figure>
          <div class="card-body" style="display: block;">
            <h2 class="card-title">Steel Structure Design</h2>
            <p class="card-text">Structural analysis and design of an eight-story residential steel building in Tehran</p>
          </div>
        </div>
      </a>
    </div>
    <div class="col">
      <a href="/design/Concrete%20Project/" style="display: block; color: inherit; text-decoration: none;">
        <div class="card h-100 hoverable" style="display: block !important; visibility: visible !important; opacity: 1 !important;">
          <figure style="display: block; margin: 0;">
            <img src="/assets/img/Design/Concrete%20Project/cover.png" class="card-img-top" alt="Reinforced concrete structural model" style="display: block; width: 100%; height: auto;">
          </figure>
          <div class="card-body" style="display: block;">
            <h2 class="card-title">Reinforced Concrete Structure Design</h2>
            <p class="card-text">Structural analysis and design of a nine-level reinforced concrete residential building in Isfahan</p>
          </div>
        </div>
      </a>
    </div>
    <div class="col">
      <a href="/design/Water%20and%20Wastewater%20Project/" style="display: block; color: inherit; text-decoration: none;">
        <div class="card h-100 hoverable" style="display: block !important; visibility: visible !important; opacity: 1 !important;">
          <figure style="display: block; margin: 0;">
            <img src="/assets/img/Design/Water%20and%20Wastewater%20Project/lole.png" class="card-img-top" alt="Urban water supply and wastewater network map" style="display: block; width: 100%; height: auto;">
          </figure>
          <div class="card-body" style="display: block;">
            <h2 class="card-title">Urban Water Supply &amp; Wastewater Network Design</h2>
            <p class="card-text">Design and hydraulic analysis of water supply and wastewater collection networks for Masjed Soleiman City</p>
          </div>
        </div>
      </a>
    </div>
  </div>

  <h2 class="category">Graphic Design Works</h2>

  <div class="row row-cols-1 row-cols-md-3">
    {% assign graphic_design = site.design | where: "category", "Graphic" | sort: "importance" %}
    {% for project in graphic_design %}
      {% include projects.liquid %}
    {% endfor %}
  </div>

</div>
