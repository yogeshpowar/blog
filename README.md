<a href="{{ '/aboutMe' | relative_url }}"><img class="profile-photo" src="{{ '/assets/images/yap.jpg' | relative_url }}" alt="LIFE"></a>

* [About Me]({{ '/aboutMe' | relative_url }})

# Blogs

Latest posts first. Older posts are in the [archive](#archive) below, or browse them by [tags]({{ '/tags' | relative_url }}).

{% assign recent_count = 10 %}
<ul class="post-list">
  {% for post in site.posts limit: recent_count %}
    <li>
      <a class="post-list-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <div class="post-list-meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
        {% for tag in post.tags %}
          <a class="tag" href="{{ '/tags' | relative_url }}#{{ tag }}">{{ tag }}</a>
        {% endfor %}
      </div>
      {% if post.description %}
        <div class="post-list-desc">{{ post.description }}</div>
      {% endif %}
    </li>
  {% endfor %}
</ul>

<h2 id="archive">Archive</h2>

{% assign older_posts = site.posts | slice: recent_count, site.posts.size %}
{% assign posts_by_year = older_posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in posts_by_year %}
<h3 class="archive-year">{{ year.name }}</h3>
<ul class="archive-list">
  {% for post in year.items %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d" }}</time>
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
