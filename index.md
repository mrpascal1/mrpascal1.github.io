---
layout: default
---

<img class="profile-picture" src="{{ '/imgs/profile.jpg' | relative_url }}" alt="Photo of Shahid Raza Ansari">

Hi, I'm **Shahid**, a software engineer who builds Android apps and the backends behind them. On the client I work mostly in Kotlin and Jetpack Compose, on the server in Go, Node.js and Python, and lately I've been spending a lot of my time with LLMs and AI agents.<br><br>
This is where I write about the things I run into while building software, from Android internals and app security to backend systems and AI tooling. I also teach small [live courses]({{ '/courses/' | relative_url }}) on these topics.

* * *

## Tech skills
*   <b>Programming Languages:</b> Kotlin, Java, Python, Node.js, Go, C<br>
*   <b>Tools and Technologies:</b> Android Studio, Visual Studio, IntelliJ IDEA, Git.<br>
*   <b>Database:</b> MySQL, NoSQL

* * *

### Live Courses
Small live batches where I teach what I use at work. Pick one and book a seat on WhatsApp.

<ul class="course-list">
  {% assign courses = site.courses | sort: "order" %}
  {% for c in courses %}
    <li><a href="{{ c.url | relative_url }}">{{ c.title }}</a> <small>· {{ c.duration }}{% if c.price != "" %} · {{ c.price }}{% endif %}{% if c.status == "upcoming" %} · waitlist{% endif %}</small></li>
  {% endfor %}
</ul>
<div class="more"><h4><u><a href="{{ '/courses/' | relative_url }}">See all courses →</a></u></h4></div>

* * *

### Recent Blog
{% for post in site.posts limit:1 %}
<div class="blog recent"><h3><u><a href="{{ post.url | relative_url }}">{{ post.title }}</a></u></h3><small>{{ post.date | date: "%-d %B %Y" }}</small>{{ post.excerpt }}</div>
{% endfor %}
<div class="more"><h4><u><a href="{{ '/blogs' | relative_url }}">View All →</a></u></h4></div>
