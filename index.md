---
layout: archive
permalink: /
---
<style>
  #page-title { display: none; }
  .archive h2 { margin-top: 1.5rem; }
</style>

<h2>Computer Science</h2>
{% for post in site.categories['cs'] %}
  {% include archive-single.html %}
{% endfor %}

<h2>ACL injury</h2>
{% for post in site.categories['acl-injury'] %}
  {% include archive-single.html %}
{% endfor %}
