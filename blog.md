---
title: Writing
layout: default
permalink: /blog/
description: "Notes from building small AI samples in .NET: Azure AI Foundry, Semantic Kernel, agents, RAG and running models locally."
---

<div class="wrap">
  <header class="page-head">
    <h1>Writing</h1>
    <p>Each post comes from a small sample I built to see how something actually behaves. The code for all of them is on <a href="https://github.com/jijith1309/ai-apps-collection">GitHub</a>.</p>
  </header>

  {% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
  {% for year in years %}
  <section class="year-group" aria-labelledby="y{{ year.name }}">
    <h2 id="y{{ year.name }}">{{ year.name }}</h2>
    <ul class="post-list">
      {% for post in year.items %}
      <li>
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %b" }}</time>
        <div>
          <a class="post-list__title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
          <p>{{ post.description | default: post.excerpt | strip_html | truncatewords: 28 }}</p>
        </div>
      </li>
      {% endfor %}
    </ul>
  </section>
  {% else %}
  <p>Nothing here yet.</p>
  {% endfor %}
</div>
