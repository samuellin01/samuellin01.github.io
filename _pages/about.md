---
layout: about
title: About
permalink: /
# TODO(Samuel): remove the under-construction banner (the <span> line) once the placeholders are replaced.
subtitle: >
  <span style="display: block; margin: 0.75rem 0 1rem; padding: 1rem 1.25rem; background: #ffc107; color: #212529;
  border: 3px solid #e0a800; border-radius: 6px; font-size: 1.35rem; font-weight: 700; text-align: center;">
  🚧 This website is under construction. Some details below are placeholders and will be updated soon. 🚧</span>
  Research Engineer, Meta &middot; Incoming Founding Engineer, Infravana

# Everything below the subtitle is rendered from this page body (not the layout's profile/news/papers/social
# flags), so the sections, photo, icon row and styling are all controlled here without overriding theme files.
# Shown automatically when assets/img/prof_pic.jpg exists; otherwise an "SL" monogram is shown.
# Update photo_alt to describe whatever image is there (e.g. a placeholder portrait).
photo_alt: Placeholder portrait of Claude Shannon
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

{% assign photo = site.static_files | where: "path", "/assets/img/prof_pic.jpg" | first %}
{% assign cv_file = site.static_files | where: "path", "/assets/pdf/cv.pdf" | first %}
{% assign socials = site.data.socials %}

<style>
  :root {
    --sl-accent: #1f5f8b;
    --sl-accent-hover: #123f60;
    --sl-on-accent: #ffffff;
    --sl-border: rgba(110, 120, 135, 0.28);
    --sl-card-bg: rgba(110, 120, 135, 0.06);
  }
  html[data-theme="dark"] {
    --sl-accent: #8ec5e8;
    --sl-accent-hover: #c4e2f5;
    --sl-on-accent: #10202c;
    --sl-border: rgba(200, 210, 220, 0.22);
    --sl-card-bg: rgba(200, 210, 220, 0.05);
  }
  html,
  html[data-theme] {
    --global-theme-color: var(--sl-accent) !important;
    --global-hover-color: var(--sl-accent-hover) !important;
  }
  html {
    scroll-behavior: smooth;
  }
  @media (prefers-reduced-motion: reduce) {
    html {
      scroll-behavior: auto;
    }
  }
  #sl-home p,
  #sl-home li,
  #sl-home td,
  #sl-home th {
    font-size: 1.0625rem;
    line-height: 1.65;
  }
  #sl-home p {
    margin-bottom: 1rem;
  }
  #sl-home a {
    color: var(--sl-accent);
    text-decoration: none;
  }
  #sl-home a:hover,
  #sl-home a:focus-visible {
    color: var(--sl-accent-hover);
    text-decoration: underline;
    text-underline-offset: 3px;
  }
  #sl-home section {
    scroll-margin-top: 80px;
  }
  #sl-home .sl-h2 {
    font-size: 1.6rem;
    font-weight: 600;
    margin: 2.75rem 0 1rem;
    padding-bottom: 0.35rem;
    border-bottom: 1px solid var(--sl-border);
  }
  #sl-home .sl-bio {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 200px;
    gap: 2rem;
    align-items: start;
  }
  #sl-home .sl-photo {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    object-fit: cover;
    display: block;
  }
  #sl-home .sl-monogram {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 4rem;
    font-weight: 600;
    letter-spacing: 0.05em;
    color: var(--sl-on-accent);
    background: var(--sl-accent);
    user-select: none;
  }
  #sl-home .sl-socials {
    display: flex;
    flex-wrap: wrap;
    gap: 1.1rem;
    margin-top: 1.25rem;
    font-size: 1.5rem;
  }
  #sl-home .sl-socials a {
    color: inherit;
    opacity: 0.85;
  }
  #sl-home .sl-socials a:hover,
  #sl-home .sl-socials a:focus-visible {
    color: var(--sl-accent);
    opacity: 1;
    text-decoration: none;
  }
  #sl-home .sl-news {
    width: 100%;
    border-collapse: collapse;
  }
  #sl-home .sl-news th,
  #sl-home .sl-news td {
    padding: 0.45rem 0;
    vertical-align: top;
    border: 0;
  }
  #sl-home .sl-news th {
    width: 6.5rem;
    white-space: nowrap;
    font-weight: 600;
    opacity: 0.75;
    padding-right: 1rem;
  }
  #sl-home .sl-news tr + tr th,
  #sl-home .sl-news tr + tr td {
    border-top: 1px solid var(--sl-border);
  }
  #sl-home .sl-news td p {
    margin: 0;
  }
  #publications ol.bibliography {
    list-style: none;
    padding-left: 0;
    margin: 0;
  }
  #publications ol.bibliography > li {
    margin: 0 0 1.5rem;
    padding: 0;
  }
  #publications abbr.badge {
    color: #ffffff;
    font-weight: 600;
  }
  #publications a.btn {
    color: var(--sl-accent) !important;
    border: 1px solid var(--sl-accent) !important;
    border-radius: 4px;
    background: transparent;
    font-size: 0.78rem;
    padding: 0.1rem 0.55rem;
    margin: 0.35rem 0.35rem 0 0;
  }
  #publications a.btn:hover,
  #publications a.btn:focus-visible {
    color: var(--sl-on-accent) !important;
    background: var(--sl-accent) !important;
    text-decoration: none;
  }
  @media (min-width: 768px) {
    #publications ol.bibliography > li > .row > div:first-child {
      flex: 0 0 30%;
      max-width: 30%;
    }
    #publications ol.bibliography > li > .row > div:nth-child(2) {
      flex: 1 1 0;
      max-width: none;
    }
  }
  #publications img {
    max-width: 100%;
    height: auto;
  }
  #sl-home .sl-cards {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  #sl-home .sl-card {
    border: 1px solid var(--sl-border);
    background: var(--sl-card-bg);
    border-radius: 8px;
    padding: 1rem 1.15rem;
  }
  #sl-home .sl-card h3 {
    font-size: 1.1rem;
    font-weight: 600;
    margin: 0 0 0.4rem;
  }
  #sl-home .sl-card p {
    margin: 0;
    font-size: 1rem;
  }
  #sl-home .sl-btn {
    display: inline-block;
    padding: 0.55rem 1.1rem;
    border-radius: 6px;
    font-weight: 600;
    color: var(--sl-on-accent);
    background: var(--sl-accent);
    border: 1px solid var(--sl-accent);
  }
  #sl-home .sl-btn:hover,
  #sl-home .sl-btn:focus-visible {
    color: var(--sl-on-accent);
    background: var(--sl-accent-hover);
    border-color: var(--sl-accent-hover);
    text-decoration: none;
  }
  #sl-home .sl-updated {
    margin-top: 3rem;
    font-size: 0.9rem;
    opacity: 0.7;
  }
  footer,
  footer.fixed-bottom,
  footer.sticky-bottom {
    background-color: transparent !important;
    color: inherit !important;
    border-top: 1px solid var(--sl-border);
  }
  footer a {
    color: var(--sl-accent) !important;
  }
  @media (max-width: 640px) {
    #sl-home .sl-bio {
      grid-template-columns: minmax(0, 1fr);
      gap: 1.25rem;
    }
    #sl-home .sl-bio-media {
      order: -1;
      justify-self: center;
    }
    #sl-home .sl-photo,
    #sl-home .sl-monogram {
      width: 180px;
      height: 180px;
    }
    #sl-home .sl-cards {
      grid-template-columns: minmax(0, 1fr);
    }
    #sl-home .sl-news th {
      width: 5.5rem;
    }
  }
</style>

<div id="sl-home">
  <section id="about" class="sl-bio">
    <div class="sl-bio-text">
      <p>I'm a Research Engineer at <a href="https://about.meta.com/">Meta</a> in the Backbone and Datacenter Planning org, where I have worked as a contractor since October 2024. I work on LLM and multi-agent systems, retrieval-augmented generation (RAG), network telemetry and schemas, and agent evaluation.</p>
      <p>On January 1, 2027, I will join Infravana as a Founding Engineer / Member of Technical Staff.</p>
      <p>I received my A.B. in Computer Science from <a href="https://seas.harvard.edu/computer-science">Harvard</a> in 2024, <em>cum laude</em>. My thesis was advised by <a href="https://minlanyu.seas.harvard.edu/">Minlan Yu</a>.</p>
      <div class="sl-socials" aria-label="Profiles and contact">
        {% if socials.scholar_userid %}<a href="https://scholar.google.com/citations?user={{ socials.scholar_userid }}" title="Google Scholar" aria-label="Google Scholar"><i class="ai ai-google-scholar" aria-hidden="true"></i></a>{% endif %}
        {% if socials.orcid_id %}<a href="https://orcid.org/{{ socials.orcid_id }}" title="ORCID" aria-label="ORCID"><i class="ai ai-orcid" aria-hidden="true"></i></a>{% endif %}
        {% if socials.github_username %}<a href="https://github.com/{{ socials.github_username }}" title="GitHub" aria-label="GitHub"><i class="fa-brands fa-github" aria-hidden="true"></i></a>{% endif %}
        {% if socials.linkedin_username %}<a href="https://www.linkedin.com/in/{{ socials.linkedin_username }}" title="LinkedIn" aria-label="LinkedIn"><i class="fa-brands fa-linkedin" aria-hidden="true"></i></a>{% endif %}
        {% if socials.email %}<a href="mailto:{{ socials.email }}" title="Email {{ socials.email }}" aria-label="Email"><i class="fa-solid fa-envelope" aria-hidden="true"></i></a>{% endif %}
      </div>
    </div>
    <div class="sl-bio-media">
      {% if photo %}
      <img class="sl-photo" src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="{{ page.photo_alt | default: 'Portrait of Samuel Lin' | escape }}" width="200" height="200">
      {% else %}
      <div class="sl-monogram" role="img" aria-label="Samuel Lin">SL</div>
      {% endif %}
    </div>
  </section>
  <section id="news">
    <h2 class="sl-h2">News</h2>
    <table class="sl-news">
      {% assign news_items = site.news | sort: "date" | reverse %}
      {% for item in news_items limit: 6 %}
      <tr>
        <th scope="row">{{ item.date | date: "%b %Y" }}</th>
        <td>{{ item.content | remove: "<p>" | remove: "</p>" | strip }}</td>
      </tr>
      {% endfor %}
    </table>
  </section>
  <section id="publications">
    <h2 class="sl-h2">Selected Publications</h2>
    <div class="publications">
      {% bibliography --group_by none --query @*[selected=true]* %}
    </div>
  </section>
  <section id="projects">
    <h2 class="sl-h2">Projects</h2>
    <div class="sl-cards">
      <div class="sl-card">
        <h3>SWE-Bench-Pro evaluation infrastructure</h3>
        <p>The harness used to measure Confucius Code Agent's 59.0% Resolve@1 with GPT-5.2.</p>
      </div>
      <div class="sl-card">
        <h3>PathRAG retriever</h3>
        <p>Retrieval for AI agents that author a hyperscale network's models; improves Recall@10 by 5.3%.</p>
      </div>
      <div class="sl-card">
        <h3>Mosaic</h3>
        <p>A graph-based persistent semantic layer; improves accuracy by 14% and reduces discovery effort by 47%.</p>
      </div>
    </div>
  </section>
  {% if cv_file %}
  <section id="cv">
    <h2 class="sl-h2">CV</h2>
    <p><a class="sl-btn" href="{{ '/assets/pdf/cv.pdf' | relative_url }}">Download CV (PDF)</a></p>
  </section>
  {% endif %}
  <p class="sl-updated">Last updated: {{ site.time | date: "%b %Y" }}</p>
</div>

<script>
  (function () {
    /* Add in-page section links to the theme navbar by cloning its existing "About" item,
       so they inherit the theme's styling. If the navbar markup is not found, nothing changes. */
    var list = document.querySelector("#navbarNav .navbar-menu-list") || document.querySelector("#navbarNav ul");
    if (!list) {
      return;
    }
    var base = "{{ '/' | relative_url }}";
    var home = null;
    Array.prototype.forEach.call(list.children, function (li) {
      var a = li.querySelector("a[href]");
      if (!home && a && a.pathname === base && !a.hash) {
        home = li;
      }
    });
    if (!home) {
      return;
    }
    var homeLink = home.querySelector("a[href]");
    homeLink.textContent = "About";
    homeLink.setAttribute("href", base + "#about");
    var links = [
      ["News", base + "#news"],
      ["Publications", base + "#publications"],
      ["Projects", base + "#projects"]
    ];
    {% if cv_file %}links.push(["CV", "{{ '/assets/pdf/cv.pdf' | relative_url }}"]);{% endif %}
    var after = home;
    links.forEach(function (item) {
      var li = home.cloneNode(true);
      li.classList.remove("active");
      var a = li.querySelector("a[href]");
      a.textContent = item[0];
      a.setAttribute("href", item[1]);
      a.removeAttribute("aria-current");
      after.parentNode.insertBefore(li, after.nextSibling);
      after = li;
    });
    /* Close the collapsed mobile menu after an in-page link is tapped. */
    list.addEventListener("click", function (event) {
      var target = event.target.closest ? event.target.closest("a[href*='#']") : null;
      var menu = document.getElementById("navbarNav");
      if (target && menu && menu.classList.contains("show")) {
        menu.classList.remove("show");
        var toggler = document.querySelector(".navbar-toggler");
        if (toggler) {
          toggler.setAttribute("aria-expanded", "false");
          toggler.classList.add("collapsed");
        }
      }
    });
  })();
</script>
