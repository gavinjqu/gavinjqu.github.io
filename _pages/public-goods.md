---
layout: page
title: public goods
permalink: /public-goods/
description: Writing and open-source resources for economists and economics students.
nav: true
nav_order: 3
---

<div class="research-list">

  <h2 class="research-section" id="github-resources">GitHub Resources</h2>
  {% assign resources = site.projects | where: "category", "github" | sort: "importance" %}
  {% for entry in resources %}
    {% include research_entry.liquid entry=entry %}
  {% endfor %}

  <h2 class="research-section" id="blog">Blog</h2>
  <ul class="research-posts">
  {% for post in site.posts %}
    <li>
      <span class="post-date">{{ post.date | date: "%b %Y" }}</span>
      <span>
      {% if post.redirect contains '://' %}
        <a href="{{ post.redirect }}" target="_blank" rel="noopener">{{ post.title }}</a>
        {% if post.external_source %}<span class="post-source">&middot; {{ post.external_source }} <i class="fa-solid fa-arrow-up-right-from-square fa-xs"></i></span>{% endif %}
      {% elsif post.redirect %}
        <a href="{{ post.redirect | relative_url }}">{{ post.title }}</a>
      {% else %}
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% endif %}
      </span>
    </li>
  {% endfor %}
  </ul>
  <p><a href="{{ '/blog/' | relative_url }}">Browse the full blog with summaries &rarr;</a></p>

</div>
