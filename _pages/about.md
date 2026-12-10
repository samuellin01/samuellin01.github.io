---
layout: about
title: About
permalink: /

# Everything below the name is rendered from this page body (not the layout's profile/news/papers/social
# flags), so the sections, photo, icon row and styling are all controlled here without overriding theme files.
# Shown automatically when assets/img/prof_pic.jpg exists; otherwise an "SL" monogram is shown.
# Shown uncropped with rounded corners (.sl-photo-frame); 240px wide on desktop, 200px on mobile, height follows the photo.
photo_alt: Samuel Lin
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
  }
  html[data-theme="dark"] {
    --sl-accent: #8ec5e8;
    --sl-accent-hover: #c4e2f5;
    --sl-on-accent: #10202c;
    --sl-border: rgba(200, 210, 220, 0.22);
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
    grid-template-columns: minmax(0, 1fr) 240px;
    gap: 2rem;
    align-items: start;
  }
  #sl-home .sl-photo-frame {
    width: 240px;
    border-radius: 10px;
    overflow: hidden;
  }
  #sl-home .sl-photo-frame img {
    display: block;
    width: 100%;
    max-width: 100%;
    height: auto;
    filter: contrast(1.08) saturate(1.06);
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
  #sl-home p.sl-location {
    margin: 0.25rem 0 0;
    font-size: 0.95rem;
    opacity: 0.75;
  }
  #sl-home p.sl-location i {
    margin-right: 0.3rem;
  }
  #sl-home .sl-socials {
    display: flex;
    flex-wrap: wrap;
    margin-top: 0.5rem;
    font-size: 1rem;
  }
  #sl-home .sl-socials a {
    color: var(--sl-accent);
  }
  #sl-home .sl-socials a + a::before {
    content: "\00b7";
    display: inline-block;
    margin: 0 0.6rem;
    color: var(--global-text-color);
    opacity: 0.5;
  }
  #sl-home .sl-socials a:hover,
  #sl-home .sl-socials a:focus-visible {
    color: var(--sl-accent-hover);
  }
  #sl-home .sl-recent {
    width: 100%;
    border-collapse: collapse;
  }
  #sl-home .sl-recent th,
  #sl-home .sl-recent td {
    padding: 0.45rem 0;
    vertical-align: top;
    border: 0;
  }
  #sl-home .sl-recent th {
    width: 6.5rem;
    white-space: nowrap;
    font-weight: 600;
    opacity: 0.75;
    padding-right: 1rem;
  }
  #sl-home .sl-recent tr + tr th,
  #sl-home .sl-recent tr + tr td {
    border-top: 1px solid var(--sl-border);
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
  /* Teaser beside the text from 576px up (the theme's own column is too narrow on large phones);
     stacked, figure above text, on phones. */
  @media (min-width: 576px) {
    #publications ol.bibliography > li > .row > div:first-child {
      flex: 0 0 30%;
      max-width: 30%;
    }
    #publications ol.bibliography > li > .row > div:nth-child(2) {
      flex: 1 1 0;
      max-width: none;
    }
  }
  @media (max-width: 575.98px) {
    #publications ol.bibliography > li > .row > div:first-child,
    #publications ol.bibliography > li > .row > div:nth-child(2) {
      flex: 0 0 100%;
      max-width: 100%;
    }
    #publications ol.bibliography > li > .row > div:first-child {
      margin-bottom: 0.75rem;
    }
  }
  /* Every teaser gets the same 3:2 frame; figures are scaled to fit (never cropped) on white. */
  #publications img {
    display: block;
    width: 100%;
    max-width: 100%;
    height: auto;
    aspect-ratio: 3 / 2;
    object-fit: contain;
    background: #ffffff;
    border: 1px solid var(--sl-border);
    border-radius: 6px;
    box-shadow: none;
    padding: 4px;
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
    #sl-home .sl-photo-frame {
      width: 200px;
    }
    #sl-home .sl-monogram {
      width: 180px;
      height: 180px;
    }
  }
  /* Two-way theme toggle: show the sun in light mode and the moon in dark mode (no "system" icon). */
  #light-toggle #light-toggle-system {
    display: none !important;
  }
  html[data-theme="dark"] #light-toggle #light-toggle-dark,
  html:not([data-theme="dark"]) #light-toggle #light-toggle-light {
    display: inline-block !important;
  }
  html[data-theme="dark"] #light-toggle #light-toggle-light,
  html:not([data-theme="dark"]) #light-toggle #light-toggle-dark {
    display: none !important;
  }
  /* The name at the top links to the homepage; looks like plain text (link added by the script below). */
  .post-header h1 a.sl-name,
  .post-header h1 a.sl-name:hover,
  .post-header h1 a.sl-name:focus {
    color: inherit !important;
    text-decoration: none !important;
    border-bottom: none !important;
  }
  /* Whole name in one weight (the theme's default bolds only the first name). */
  .post-header h1,
  h1.post-title {
    font-weight: 700;
  }
</style>

<div id="sl-home">
  <section id="about" class="sl-bio">
    <div class="sl-bio-text">
      <p>I'm a researcher at Meta, where I work on AI agent harnesses, retrieval systems, and datacenter networks.</p>
      <p>I received my bachelor's degree in Computer Science from Harvard in 2024, where I was advised by Prof. Minlan Yu.</p>
      <p class="sl-location"><i class="fa-solid fa-location-dot" aria-hidden="true"></i> San Francisco Bay Area</p>
      <div class="sl-socials" aria-label="Profiles and contact">
        {% if socials.scholar_userid %}<a href="https://scholar.google.com/citations?user={{ socials.scholar_userid }}">Google Scholar</a>{% endif %}
        {% if socials.orcid_id %}<a href="https://orcid.org/{{ socials.orcid_id }}">ORCID</a>{% endif %}
        {% if socials.github_username %}<a href="https://github.com/{{ socials.github_username }}">GitHub</a>{% endif %}
        {% if socials.linkedin_username %}<a href="https://www.linkedin.com/in/{{ socials.linkedin_username }}">LinkedIn</a>{% endif %}
        <a id="sl-email" href="#">Email</a>
      </div>
    </div>
    <div class="sl-bio-media">
      {% if photo %}
      <div class="sl-photo-frame"><img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="{{ page.photo_alt | default: 'Samuel Lin' | escape }}" width="838" height="915"></div>
      {% else %}
      <div class="sl-monogram" role="img" aria-label="Samuel Lin">SL</div>
      {% endif %}
    </div>
  </section>
  <section id="recent">
    <h2 class="sl-h2">Recent</h2>
    <table class="sl-recent">
      {% assign recent_items = site.news | sort: "date" | reverse %}
      {% for item in recent_items limit: 4 %}
      <tr>
        <th scope="row">{{ item.date | date: "%b %Y" }}</th>
        <td>{{ item.content | markdownify | remove: "<p>" | remove: "</p>" | strip }}</td>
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
      ["Publications", base + "#publications"]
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

  (function () {
    /* Make the big name at the top of the page a link to the homepage. */
    var h1 = document.querySelector(".post-header h1.post-title") || document.querySelector(".post-header h1");
    if (!h1 || h1.querySelector("a")) {
      return;
    }
    var a = document.createElement("a");
    a.className = "sl-name";
    a.href = "{{ site.url }}{{ site.baseurl }}/";
    while (h1.firstChild) {
      a.appendChild(h1.firstChild);
    }
    h1.appendChild(a);
  })();

  (function () {
    /* The theme uses the image file name as a teaser's alt text; describe the figure instead. */
    var alts = {
      "cca.png": "Confucius Code Agent architecture: an orchestrator and extensions sharing long-term memory and acting on the environment",
      "confucius.png": "Confucius framework architecture: applications built on network tool DSLs, primitives and basic operators, with a validation layer"
    };
    var imgs = document.querySelectorAll("#publications img");
    for (var i = 0; i < imgs.length; i++) {
      var file = (imgs[i].getAttribute("src") || "").split("/").pop();
      if (alts[file]) {
        imgs[i].alt = alts[file];
      } else if (file === "placeholder.png") {
        imgs[i].alt = "";
      }
    }
  })();

  (function () {
    /* Click-to-enlarge for teaser figures, capped at about 1000px wide (or 70% of the window).
       The theme's zoom.js zooms every [data-zoomable] image to fill the screen; this handler runs
       first (it is registered before the theme's deferred script), takes the teasers out of that
       selector and zooms them with a margin instead. */
    document.addEventListener("DOMContentLoaded", function () {
      if (typeof mediumZoom !== "function") {
        return;
      }
      var imgs = Array.prototype.slice.call(document.querySelectorAll("#publications img[data-zoomable]"));
      if (!imgs.length) {
        return;
      }
      imgs.forEach(function (img) {
        img.removeAttribute("data-zoomable");
      });
      var margin = function () {
        var W = window.innerWidth;
        var H = window.innerHeight;
        var target = Math.min(W * 0.7, 1000, H * 0.8 * 1.5);
        return Math.max(24, Math.min((W - target) / 2, (H - target / 1.5) / 2));
      };
      var zoom = mediumZoom(imgs, {
        background: getComputedStyle(document.documentElement).getPropertyValue("--global-bg-color") + "ee",
        margin: margin()
      });
      window.addEventListener("resize", function () {
        zoom.update({ margin: margin() });
      });
    });
  })();

  (function () {
    /* Two-way theme toggle. The theme's own button cycles system -> light -> dark; this replaces that
       with light <-> dark. Visitors start on their OS setting until they click. Uses the theme's
       global functions from assets/js/theme.js; if they are missing, the theme's behaviour is kept. */
    if (typeof toggleThemeSetting !== "function" || typeof setThemeSetting !== "function" || typeof determineComputedTheme !== "function") {
      return;
    }
    toggleThemeSetting = function () {
      setThemeSetting(determineComputedTheme() === "dark" ? "light" : "dark");
    };
    var btn = document.getElementById("light-toggle");
    if (btn) {
      btn.title = "Toggle dark mode";
      btn.setAttribute("aria-label", "Toggle dark mode");
    }
  })();

  (function () {
    /* The email address is stored reversed and assembled here, so it never appears as plain text
       in the page source or the repo, where address-harvesting bots look for it. */
    var a = document.getElementById("sl-email");
    if (!a) {
      return;
    }
    var e = "moc.liamg@0220nilleumas".split("").reverse().join("");
    a.href = "mailto:" + e;
    a.title = e;
  })();
</script>
