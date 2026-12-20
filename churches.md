---
layout: default
title: Churches
permalink: /churches/
description: Orthodox churches in the Portland, Oregon area, with jurisdictions, maps and Sunday services.
---

The churches are listed by their proximity to downtown Portland.

<p class="note">Service times can change, especially on feast days. Please check each parish's website or contact the parish before visiting.</p>

<div class="table-scroll">
<table class="churches">
  <thead>
    <tr><th scope="col">Church</th><th scope="col">Jurisdiction</th><th scope="col">City and map</th><th scope="col">Sunday services</th></tr>
  </thead>
  <tbody>
  {% for c in site.data.churches %}
    <tr>
      <td>
        <a href="{{ c.url }}">{{ c.name }}</a>
        {% if c.facebook %}<br><a class="fb" href="{{ c.facebook }}">Facebook</a>{% endif %}
      </td>
      <td>{% if c.jurisdiction_url %}<a href="{{ c.jurisdiction_url }}">{{ c.jurisdiction }}</a>{% else %}{{ c.jurisdiction }}{% endif %}{% if c.tradition %}<br>{{ c.tradition }}{% endif %}</td>
      <td>{{ c.city }}<br><a href="https://www.google.com/maps/d/viewer?mid={{ site.map_id }}&amp;ll={{ c.lat }}%2C{{ c.lng }}&amp;z={{ c.zoom }}">map</a></td>
      <td>
        {% if c.services %}<ul>{% for s in c.services %}<li>{{ s }}</li>{% endfor %}</ul>{% endif %}
        {% if c.services_note %}{{ c.services_note }}{% endif %}
      </td>
    </tr>
  {% endfor %}
  </tbody>
</table>
</div>
