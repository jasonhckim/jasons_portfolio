---
layout: default
title: "Writing"
description: "Notes on shipping AI in production for fashion wholesale and DTC."
permalink: /writing/
---
<article class="prose-page">
  <div class="wrap wrap-narrow">
    <a class="back-link" href="{{ '/' | relative_url }}">← Home</a>
    <header class="page-head">
      <h1>Writing</h1>
      <p class="lede">Notes on shipping AI in production for fashion wholesale and DTC.</p>
    </header>

    {%- assign posts = site.posts -%}
    {%- if posts.size > 0 -%}
    <ul class="post-list">
      {%- for post in posts -%}
      <li class="post-list-item {% if post.published == false %}post-list-draft{% endif %}">
        <time class="post-list-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
        <h2 class="post-list-title">
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
          {%- if post.published == false -%}<span class="badge-draft">Draft</span>{%- endif -%}
        </h2>
        {%- if post.description -%}<p class="post-list-desc">{{ post.description }}</p>{%- endif -%}
      </li>
      {%- endfor -%}
    </ul>
    {%- else -%}
    <p class="muted">The first posts are in draft — check back soon.</p>
    {%- endif -%}
  </div>
</article>
