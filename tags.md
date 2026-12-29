---
layout: default
title: "Теги / Tags"
permalink: /tags/
---

{% include lang-head.html %}
{% include lang-switch.html %}

<h1>
  <span class="lang-ru">Все теги</span>
  <span class="lang-en">All tags</span>
</h1>

{% for tag in site.tags %}
  {% assign slug = tag[0] %}
  {% assign info = site.data.tags[slug] %}
  <h2 id="{{ slug }}">
    <span class="lang-ru">{{ info.ru | default: slug }}</span>
    <span class="lang-en">{{ info.en | default: slug }}</span>
  </h2>
  <ul>
    {% for post in tag[1] %}
      <li>
        <a href="{{ post.url | relative_url }}">
          <span class="lang-ru">{{ post.title_ru }}</span>
          <span class="lang-en">{{ post.title_en }}</span>
        </a>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
