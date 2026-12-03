---
layout: about
title: about
permalink: /
# TODO(Samuel): remove the under-construction banner (the <span> line) once the placeholders are replaced.
subtitle: >
  <span style="display: block; margin: 0.75rem 0 1rem; padding: 1rem 1.25rem; background: #ffc107; color: #212529;
  border: 3px solid #e0a800; border-radius: 6px; font-size: 1.35rem; font-weight: 700; text-align: center;">
  🚧 This website is under construction. Some details below are placeholders and will be updated soon. 🚧</span>
  Research Engineer, Meta &middot; Incoming Founding Engineer, Infravana

profile:
  align: right
  image: prof_pic.jpg # TODO(Samuel): replace assets/img/prof_pic.jpg with your headshot
  image_circular: false
  more_info: >
    <p><a href="mailto:samuellin0220@gmail.com">samuellin0220@gmail.com</a></p>

# Sections are rendered in the page body below (not via the layout flags) so they appear in the order
# About, News, Selected Publications, Projects, CV, Contact, using only jekyll-scholar and jekyll-socials tags.
selected_papers: false
social: false
announcements:
  enabled: false
  scrollable: false
  limit: # show all news items
latest_posts:
  enabled: false
---

I'm a Research Engineer at Meta in the Backbone and Datacenter Planning org, where I have worked as a contractor since October 2024.
My research focuses on LLM and multi-agent systems, retrieval-augmented generation (RAG), network telemetry and schemas, and agent evaluation.

On January 1, 2027, I will join Infravana as a Founding Engineer / Member of Technical Staff.

I received my A.B. in Computer Science from Harvard in 2024, _cum laude_. My thesis was advised by Minlan Yu.

## News

<div class="news">
  <table class="table table-sm table-borderless">
    {% assign news_items = site.news | sort: "date" | reverse %}
    {% for item in news_items %}
      <tr>
        <th scope="row" style="width: 20%; white-space: nowrap">{{ item.date | date: "%b %Y" }}</th>
        <td>{{ item.content | remove: "<p>" | remove: "</p>" }}</td>
      </tr>
    {% endfor %}
  </table>
</div>

## Selected Publications

<div class="publications">
{% bibliography --group_by none --query @*[selected=true]* %}
</div>

## Projects / Code

<!-- TODO(Samuel): add repository or project links for each item. -->

- **SWE-Bench-Pro evaluation infrastructure for Confucius Code Agent.** The harness used to measure the agent's 59.0% Resolve@1 with GPT-5.2.
- **PathRAG retriever.** Retrieval for AI agents that author a hyperscale network's models; improves Recall@10 by 5.3%.
- **Mosaic.** A graph-based persistent semantic layer; improves accuracy by 14% and reduces discovery effort by 47%.

## CV

My CV is available as a [PDF]({{ '/assets/pdf/cv.pdf' | relative_url }}).

## Contact

<div class="social">
  <div class="contact-icons">{% social_links %}</div>
  <div class="contact-note">{{ site.contact_note }}</div>
</div>
