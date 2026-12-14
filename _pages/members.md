---
layout: page
title: 구성원
banner_en: People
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

<h2 class="lab-group-title">{{ group.group }}</h2>

{% if group.people and group.people.size > 0 %}

<div class="lab-people-grid{% if group.people.size == 1 %} lab-people-single{% endif %}">
{% for person in group.people %}
  <div class="lab-person-card">
    <div class="lab-person-photo"><img src="{{ person.photo | default: 'members/placeholder.png' | prepend: 'assets/img/' | relative_url }}" alt="{{ person.name }}"></div>
    <div class="lab-person-body">
      <div class="lab-person-name">{{ person.name }}</div>
      {% if person.name_en %}<div class="lab-person-en">{{ person.name_en }}</div>{% endif %}
      {% if person.position %}<div class="lab-person-pos">{{ person.position }}</div>{% endif %}
      {% if person.research %}<div class="lab-person-research">{{ person.research }}</div>{% endif %}
      {% if person.email %}<div class="lab-person-email"><a href="mailto:{{ person.email }}">{{ person.email }}</a></div>{% endif %}
    </div>
  </div>
{% endfor %}
</div>

{% else %}

<p class="lab-empty">{{ group.empty_text | default: "아직 등록된 구성원이 없습니다." }}</p>

{% endif %}

{% endfor %}
