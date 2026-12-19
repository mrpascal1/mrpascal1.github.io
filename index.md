---
layout: default
---

<!-- <img class="profile-picture" src="sherlock.jpg"> -->

Hi, I am a software engineer experienced with multiple tech stacks and am quite interested in android apps and backend engineering.<br><br>
Here, I'll try to write tech blogs about the things which I encounter during software development.

* * *

## Tech skills
*   <b>Programming Languages:</b> Kotlin, Java, Python, Node.js, Go, C<br>
*   <b>Tools and Technologies:</b> Android Studio, Visual Studio, IntelliJ IDEA, Git.<br>
*   <b>Database:</b> MySQL, NoSQL

* * *

### Recent Blog
{% for post in site.posts limit:1 %}
<div class="blog recent"><h3><u><a href="{{ post.url | relative_url }}">{{ post.title }}</a></u></h3><small>{{ post.date | date: "%-d %B %Y" }}</small>{{ post.excerpt }}</div>
{% endfor %}
<div class="more"><h4><u><a href="{{ '/blogs' | relative_url }}">View All →</a></u></h4></div>

* * *

### Live Courses
Small live batches where I teach what I use at work. Pick one and book a seat on WhatsApp.

<ul class="course-list">
  {% for c in site.data.courses %}
    <li><a href="{{ '/courses' | relative_url }}#{{ c.id }}">{{ c.title }}</a> <small>· {{ c.duration }}{% if c.price != "" %} · {{ c.price }}{% endif %}{% if c.status == "upcoming" %} · waitlist{% endif %}</small></li>
  {% endfor %}
</ul>
<div class="more"><h4><u><a href="{{ '/courses' | relative_url }}">See all courses →</a></u></h4></div>
