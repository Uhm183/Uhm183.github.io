---
layout: page
banner_en: Publications
permalink: /publications/
title: 논문
description: 연구실 논문 목록 (Publications)
nav: true
nav_order: 3
---

<!--
  이 페이지는 직접 고치지 않아도 됩니다.
  논문 추가는 _bibliography/papers.bib 파일에서 하세요.
  (Google Scholar에서 논문 옆 "인용" → "BibTeX" 을 눌러 나온 글을 그대로 복사해 붙여넣으면 됩니다.)
-->

<p class="lab-pub-summary">남기택 교수는 지금까지 <strong>{{ site.data.all_pubs.size | plus: 17 }}편 이상</strong>의 논문을 발표했습니다. (PubMed 기준) 아래는 대표 논문이고, 그 아래에 전체 목록이 있습니다.</p>

<h2 class="lab-section-title">대표 논문 <span class="lab-en">Selected</span></h2>

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

<h2 class="lab-section-title">전체 논문 목록 <span class="lab-en">All Publications</span></h2>

<p class="lab-pub-note">PubMed 검색 결과를 바탕으로 정리한 목록입니다 (제1저자 · 학술지 · 연도). 각 논문의 제목과 전체 저자는 DOI 또는 PubMed 링크에서 볼 수 있습니다.</p>

<table class="lab-pub-table">
  <thead><tr><th>연도</th><th>제1저자</th><th>학술지</th><th>링크</th></tr></thead>
  <tbody>
  {% for p in site.data.all_pubs %}
    <tr>
      <td>{{ p.year }}</td>
      <td>{% if p.first == 'Nam KT' %}<strong>{{ p.first }}</strong>{% else %}{{ p.first }}{% endif %} et al.</td>
      <td><em>{{ p.journal }}</em></td>
      <td><a href="https://doi.org/{{ p.doi }}" target="_blank" rel="noopener">DOI</a> · <a href="https://pubmed.ncbi.nlm.nih.gov/{{ p.pmid }}/" target="_blank" rel="noopener">PubMed</a></td>
    </tr>
  {% endfor %}
  </tbody>
</table>
