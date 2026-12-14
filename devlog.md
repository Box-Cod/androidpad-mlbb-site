---
layout: default
title: Devlog
permalink: /devlog/
---

<div class="page-heading">
  <p class="eyebrow">DIÁRIO DE DESENVOLVIMENTO</p>
  <h1>Devlog</h1>
  <p class="page-lead">Registros curtos sobre o que foi construído, o que deu errado e como cada etapa foi validada.</p>
</div>

<div class="post-list">
  {% for post in site.posts %}
    <article class="post-card">
      <p class="post-date">{{ post.date | date: "%d/%m/%Y" }}{% if post.category %}<span> · {{ post.category }}</span>{% endif %}</p>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      {% if post.summary %}<p>{{ post.summary }}</p>{% else %}<p>{{ post.excerpt | strip_html | truncate: 190 }}</p>{% endif %}
      <a class="text-link" href="{{ post.url | relative_url }}">Ler registro →</a>
    </article>
  {% else %}
    <div class="empty-state">Ainda não há registros publicados.</div>
  {% endfor %}
</div>
