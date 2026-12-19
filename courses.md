---
layout: default
title: Live Courses · Shahid Raza Ansari
description: Live, small-batch courses on AI agents, modern Android, Android app security and system design for mobile developers.
---

## Courses

Live classes in small batches, taught by me. Book a seat on WhatsApp and I'll share the next batch dates and payment details.

{% for c in site.data.courses %}
* * *

<div class="course" id="{{ c.id }}">
  <h3>{{ c.title }}</h3>
  {%- assign meta = "" | split: "" -%}
  {%- if c.level != "" %}{% assign meta = meta | push: c.level %}{% endif -%}
  {%- if c.duration != "" %}{% assign meta = meta | push: c.duration %}{% endif -%}
  {%- if c.sessions != "" %}{% assign meta = meta | push: c.sessions %}{% endif -%}
  {%- if c.schedule != "" %}{% assign meta = meta | push: c.schedule %}{% endif -%}
  {%- if c.price != "" %}{% assign meta = meta | push: c.price %}{% endif -%}
  {%- if c.next_batch != "" %}{% assign meta = meta | push: c.next_batch %}{% endif %}
  <small>{{ meta | join: " · " }}</small>
  <p>{{ c.tagline }}</p>
  {% if c.outcomes %}
  <p class="course-learn">What you'll learn:</p>
  <ul>
    {% for o in c.outcomes %}<li>{{ o }}</li>{% endfor %}
  </ul>
  {% endif %}
  <h4><u><a href="{% include whatsapp-link.html course=c %}" target="_blank" rel="noopener">{% if c.status == "upcoming" %}Join the waitlist →{% else %}Book a seat on WhatsApp →{% endif %}</a></u></h4>
</div>
{% endfor %}

* * *

Questions about a course? <a href="{% include whatsapp-link.html %}" target="_blank" rel="noopener">Message me on WhatsApp</a>.

[back](./)
