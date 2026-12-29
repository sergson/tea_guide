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
  <h2 id="{{ tag[0] }}">
    <span class="lang-ru">{{ site.data.tags[tag[1]].ru | default: tag[0] }}</span>
    <span class="lang-en">{{ site.data.tags[tag[2]].en | default: tag[0] }}</span>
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
