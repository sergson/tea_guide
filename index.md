---
layout: default
title: "Чай / Tea"
---

{% include lang-head.html %}
{% include lang-switch.html %}

<h1>
  <span class="lang-ru">Справочник чаёв</span>
  <span class="lang-en">Tea Guide</span>
</h1>

<ul>
{% for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">
      <span class="lang-ru">{{ post.title_ru }}</span>
      <span class="lang-en">{{ post.title_en }}</span>
    </a>
    <span class="lang-ru"> — <em>{{ post.origin_ru }}</em></span>
    <span class="lang-en"> — <em>{{ post.origin_en }}</em></span>
  </li>
{% endfor %}
</ul>

<p>
  <a href="{{ '/tags/' | relative_url }}">
    <span class="lang-ru">Все теги →</span>
    <span class="lang-en">All tags →</span>
  </a>
</p>