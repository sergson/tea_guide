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
    <span class="lang-ru"> — <em>{{ post.origin_ru }}</em>{% if post.type_ru %}, {{ post.type_ru }}{% endif %}{% if post.rating %}, {{ post.rating }}/5{% endif %}</span>
    <span class="lang-en"> — <em>{{ post.origin_en }}</em>{% if post.type_en %}, {{ post.type_en }}{% endif %}{% if post.rating %}, {{ post.rating }}/5{% endif %}</span>
  </li>
{% endfor %}
</ul>

<p>
  <a href="{{ '/tags/' | relative_url }}">
    <span class="lang-ru">Все теги →</span>
    <span class="lang-en">All tags →</span>
  </a>
</p>