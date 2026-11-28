# Blogs

Grouped by Tags To view by chronological order click [here]({{ '/' | relative_url }})

{% assign tag_names = "" | split: "" %}
{% for tag in site.tags %}{% assign tag_names = tag_names | push: tag[0] %}{% endfor %}
{% assign tag_names = tag_names | sort_natural %}

<p class="tag-cloud">
{% for name in tag_names %}
<a class="tag" href="#{{ name }}">{{ name }} <span class="tag-count">{{ site.tags[name].size }}</span></a>
{% endfor %}
</p>

{% for name in tag_names %}
<h3 class="archive-year" id="{{ name }}">{{ name }}</h3>
<ul class="archive-list">
  {% for post in site.tags[name] %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %Y" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
{% endfor %}

---

* Note: Most of these blogs were first published on Google's blogger have been ported
  to Github for my love towards
  [Markdown](https://daringfireball.net/projects/markdown/),
  [Git](https://git-scm.com/), [vimwiki](https://vimwiki.github.io/)

---
Except where otherwise noted, contents are licensed under a [Creative Commons
Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) International
license
----
