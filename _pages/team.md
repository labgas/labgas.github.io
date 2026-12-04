---
layout: single
title: "Team"
permalink: /team/
author_profile: false
toc: true
toc_sticky: true
toc_label: "Groups"
header:
  image: /assets/images/lab-group.jpg
  image_description: "The LaBGAS team"
  caption: "The LaBGAS team"
---

LaBGAS is a strongly interdisciplinary group — medicine, psychology, nutrition, neuroscience,
bioengineering and biostatistics all sit in the same lab meeting. We are embedded in
[TARGID](https://gbiomed.kuleuven.be/english/research/50000625/50000628/) at KU Leuven, are a
member of the [Leuven Brain Institute](https://www.kuleuven.be/brain-institute), and work
closely with microbiology, nutrition, psychology and neuroscience groups in Leuven and beyond.

Click a biography to read it in full. Each **KU Leuven profile** link opens that person's entry
in the university's [who's who](https://www.kuleuven.be/wieiswie/en/) directory, with their
publications, memberships and contact details.

{% for g in site.data.team.groups %}
{% assign people = site.data.team.members | where: "group", g.id %}
{% if people.size > 0 %}
<div class="team-group" markdown="0">
<h2 id="{{ g.label | slugify }}">{{ g.label }}</h2>
<div class="team-list">
{% for m in people %}
  {%- comment -%}
    Initials from the first two words, not first-and-last: Dutch surname
    particles mean the last word is often not the distinguishing one
    ("Maaike Van Den Houte" would otherwise render as MH, not MV).
  {%- endcomment -%}
  {% assign words = m.name | split: " " %}
  {% assign first_initial = words[0] | slice: 0 | upcase %}
  {% if words.size > 1 %}
    {% assign second_initial = words[1] | slice: 0 | upcase %}
  {% else %}
    {% assign second_initial = "" %}
  {% endif %}
  <div class="person">
    <div class="person__aside">
      {% if m.photo %}
      <img class="person__avatar" src="{{ '/assets/images/team/' | append: m.photo | relative_url }}" alt="{{ m.name }}" loading="lazy">
      {% else %}
      <div class="person__avatar" aria-hidden="true">{{ first_initial }}{{ second_initial }}</div>
      {% endif %}
    </div>
    <div class="person__body">
      {%- comment -%}
        `no_toc` keeps the 23 individual names out of the sidebar, which is a
        list of groups — the heading level is still right for document structure
        and each person keeps a linkable anchor.
      {%- endcomment -%}
      <h3 class="person__name no_toc" id="{{ m.name | slugify: 'latin' }}">{{ m.name }}</h3>
      {% if m.title %}<p class="person__title">{{ m.title }}</p>{% endif %}

      {%- comment -%}
        Bios run to several hundred words. Show the opening sentences and put the
        remainder behind a native <details> toggle — no JavaScript, and the full
        text is still in the page for search and for anyone printing it.
        `bio_lead` is always a clean prefix of bio[0], so removing it leaves the
        rest of that paragraph without duplicating anything.
      {%- endcomment -%}
      {% if m.bio %}
        {% assign lead = m.bio_lead | default: m.bio[0] %}
        {% assign rest_first = m.bio[0] | remove_first: lead | strip %}
        {% if rest_first != "" or m.bio.size > 1 %}
        <details class="person__bio-toggle">
          <summary><span class="person__bio is-lead">{{ lead }}</span></summary>
          {% if rest_first != "" %}<p class="person__bio">{{ rest_first }}</p>{% endif %}
          {% for para in m.bio offset: 1 %}<p class="person__bio">{{ para }}</p>{% endfor %}
        </details>
        {% else %}
        <p class="person__bio">{{ lead }}</p>
        {% endif %}
      {% endif %}

      {%- comment -%}
        Personal projects (fellowships, young-investigator grants) are not
        listed in team.yml: they come from `holder` in projects.yml, and go
        first, in a filled chip, since they are the holder's own line of work.
      {%- endcomment -%}
      {% assign personal = site.data.projects.projects | where: "holder", m.name %}
      {% if personal.size > 0 %}
      <p class="person__projects">
        <span class="person__projects-label">Personal projects</span>
        {% for p in personal %}
        {% assign anchor = p.name | slugify %}
        <a class="project-chip is-personal" href="{{ '/research/#' | append: anchor | relative_url }}">{{ p.name }}</a>
        {% endfor %}
      </p>
      {% endif %}

      {% if m.projects_all %}
      <p class="person__projects">
        <span class="person__projects-label">Projects</span>
        {% if m.projects_link == false %}
        <span class="project-chip is-plain">All LaBGAS projects</span>
        {% else %}
        <a class="project-chip" href="{{ '/research/' | relative_url }}">All LaBGAS projects</a>
        {% endif %}
      </p>
      {% elsif m.projects %}
      <p class="person__projects">
        <span class="person__projects-label">Projects</span>
        {% for p in m.projects %}
          {% if p.ref %}
          <a class="project-chip" href="{{ '/research/#' | append: p.ref | relative_url }}">{{ p.title }}</a>
          {% else %}
          <a class="project-chip" href="{{ p.url }}">{{ p.title }}</a>
          {% endif %}
        {% endfor %}
      </p>
      {% endif %}

      {%- comment -%}
        Award posts name the winners in `people:` and give a short `chip:`
        label, exactly as outreach posts do (below).
      {%- endcomment -%}
      {% assign awards = site.categories.awards | where_exp: "post", "post.people contains m.name" %}
      {% if awards.size > 0 %}
      <p class="person__projects">
        <span class="person__projects-label">Awards</span>
        {% for a in awards %}
        <a class="project-chip" href="{{ a.url | relative_url }}">{{ a.chip }}</a>
        {% endfor %}
      </p>
      {% endif %}

      {%- comment -%}
        Generated by scripts/refresh_presentations.py from LaBGAScore's
        conference_presentations/ folder, keyed by name — never edited here.
      {%- endcomment -%}
      {% assign talks = site.data.presentations.people[m.name] %}
      {% if talks %}
      <p class="person__projects">
        <span class="person__projects-label">Conference presentations</span>
        {% for t in talks %}
        <a class="project-chip" href="{{ t.url }}">{{ t.label }}</a>
        {% endfor %}
      </p>
      {% endif %}

      {%- comment -%}
        Outreach posts name the lab members they feature in `people:` and give
        a short `chip:` label; validate_site.py checks the names exist.
      {%- endcomment -%}
      {% assign outreach = site.categories.outreach | where_exp: "post", "post.people contains m.name" %}
      {% if outreach.size > 0 %}
      <p class="person__projects">
        <span class="person__projects-label">Outreach</span>
        {% for o in outreach %}
        <a class="project-chip" href="{{ o.url | relative_url }}">{{ o.chip }}</a>
        {% endfor %}
      </p>
      {% endif %}

      {% if m.kuleuven_id or m.orcid or m.scholar or m.github or m.email %}
      <p class="person__links">
        {% if m.kuleuven_id %}<a href="https://www.kuleuven.be/wieiswie/en/person/{{ m.kuleuven_id }}">KU Leuven profile</a>{% endif %}
        {% if m.orcid %}<a href="https://orcid.org/{{ m.orcid }}">ORCID</a>{% endif %}
        {% if m.scholar %}<a href="{{ m.scholar }}">Scholar</a>{% endif %}
        {% if m.github %}<a href="https://github.com/{{ m.github }}">GitHub</a>{% endif %}
        {% if m.email %}<a href="mailto:{{ m.email }}">Email</a>{% endif %}
      </p>
      {% endif %}
    </div>
  </div>
{% endfor %}
</div>
</div>
{% endif %}
{% endfor %}

---

Interested in joining? See [Join us]({{ '/join/' | relative_url }}), or write to
[Lukas Van Oudenhove](mailto:lukas.vanoudenhove@kuleuven.be) about research positions and to
[Liene Bervoets](mailto:liene.bervoets@kuleuven.be) about taking part in a study.

