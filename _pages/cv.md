---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **M.Eng. in Mechanical Engineering, The University of Tokyo**
* **B.Eng. in Electrical Engineering and Automation, Zhejiang University**


Language Proficiency
======
* **English (Proficiency)** 
* **Japanese (Proficiency)**
* **Chinese (Native)**

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Research Experience
======
  <ul>{% for post in site.research reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>


