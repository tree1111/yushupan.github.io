---
layout: single
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

[Download my CV (PDF)]({{ '/files/YushuPan_CV.pdf' | relative_url }})

## Research Interests

{% include research-interest.html %}

## Education

{% include cv-entries.html entries=site.data.cv.education %}

## Industry Experience

{% include cv-entries.html entries=site.data.cv.experience %}

## Publications

{% include publication-list.html %}

## Selected Research Projects

{% include cv-entries.html entries=site.data.cv.projects %}

## Honors and Awards

{% for award in site.data.cv.awards %}
- {{ award }}
{% endfor %}

## Skills

{% for skill in site.data.cv.skills %}
- **{{ skill[0] }}:** {{ skill[1] }}
{% endfor %}
