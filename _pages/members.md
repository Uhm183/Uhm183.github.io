---
layout: page
title: 구성원
permalink: /members/
description: 연구실 구성원 (Members)
nav: true
nav_order: 2
---

<!--
  이 페이지는 직접 고치지 않아도 됩니다.
  구성원 추가·수정은 _data/members.yml 파일에서 하세요.
-->

{% for group in site.data.members %}

<h2 class="mt-4 mb-3">{{ group.group }}</h2>

{% if group.people and group.people.size > 0 %}

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 1.5rem; margin-bottom: 1.5rem;">
{% for person in group.people %}
  <div style="text-align: center;">
    <img src="{{ person.photo | default: 'members/placeholder.png' | prepend: 'assets/img/' | relative_url }}" alt="{{ person.name }}" style="width: 160px; height: 160px; object-fit: cover; border-radius: 8px; margin-bottom: 0.5rem;">
    <div><strong>{{ person.name }}</strong>{% if person.name_en %} <span class="text-muted">({{ person.name_en }})</span>{% endif %}</div>
    {% if person.position %}<div>{{ person.position }}</div>{% endif %}
    {% if person.research %}<div class="small text-muted">{{ person.research }}</div>{% endif %}
    {% if person.email %}<div class="small"><a href="mailto:{{ person.email }}">{{ person.email }}</a></div>{% endif %}
  </div>
{% endfor %}
</div>

{% else %}

<p class="text-muted">{{ group.empty_text | default: "아직 등록된 구성원이 없습니다." }}</p>

{% endif %}

{% endfor %}
