---
layout: default
title: Live Courses · Shahid Raza Ansari
description: Live, small-batch courses on AI agents, modern Android, Android app security and system design for mobile developers.
permalink: /courses/
---

## Courses

Live classes in small batches, taught by me. Open a course to see the full syllabus, what you'll build and how the batch works.

{% assign courses = site.courses | sort: "order" %}
{% for c in courses %}
* * *

<div class="course" id="{{ c.slug }}">
  <h3><a href="{{ c.url | relative_url }}">{{ c.title }}</a></h3>
  <small>{% include course-meta.html course=c %}</small>
  <p>{{ c.tagline }}</p>
  {% if c.project %}<p><b>You'll build:</b> {{ c.project }}</p>{% endif %}
  <h4><u><a href="{{ c.url | relative_url }}">See the syllabus →</a></u> &nbsp; <a class="course-book-small" href="{% include whatsapp-link.html course=c %}" target="_blank" rel="noopener">{% if c.status == "upcoming" %}Join the waitlist{% else %}Book a seat{% endif %}</a></h4>
</div>
{% endfor %}

* * *

Questions about a course? <a href="{% include whatsapp-link.html %}" target="_blank" rel="noopener">Message me on WhatsApp</a>.

[back]({{ '/' | relative_url }})
