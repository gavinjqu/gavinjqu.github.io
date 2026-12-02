---
layout: page
title: research
permalink: /research/
description: Working papers, ongoing work, theses, and presentations in health and labour economics.
nav: true
nav_order: 2
# Each section lists the _projects entries whose `category` matches `key`.
# Sections with no entries are hidden, so adding e.g. a talk with
# `category: presentations` makes that heading appear automatically.
sections:
  - key: working-papers
    title: Working Papers
  - key: work-in-progress
    title: Work in Progress
  - key: theses
    title: Theses
  - key: presentations
    title: Presentations
---

<div class="research-list">
{% for section in page.sections %}
  {% assign entries = site.projects | where: "category", section.key | sort: "importance" %}
  {% if entries.size > 0 %}
  <h2 class="research-section" id="{{ section.key }}">{{ section.title }}</h2>
  {% for entry in entries %}
    {% include research_entry.liquid entry=entry %}
  {% endfor %}
  {% endif %}
{% endfor %}
</div>
