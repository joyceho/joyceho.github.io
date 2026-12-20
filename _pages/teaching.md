---
layout: page
permalink: /courses/
title: courses
nav: true
nav_order: 6
course_groups:
  - id: "CS 171"
    title: "CS 171 - Introduction to Computer Science II"
    description: "Data structures, algorithm analysis, and object-oriented design in Java."
    level: "undergraduate"
    semesters: ["Spring 2022", "Fall 2021", "Fall 2017"]
  - id: "CS 334"
    title: "CS 334 - Machine Learning"
    description: "Fundamentals of statistical machine learning with real-world applications."
    level: "undergraduate"
    semesters: ["Spring 2024", "Fall 2023", "Fall 2019"]
  - id: "CS 377"
    title: "CS 377 - Database Systems"
    description: "Relational databases, SQL, query optimization, and database design."
    level: "undergraduate"
    semesters: ["Fall 2021", "Spring 2018", "Spring 2017", "Spring 2016"]
  - id: "CS 312"
    title: "CS 312 - Computing, AI, Ethics, and Society"
    description: "Ethical, societal, and policy implications of emerging computing and AI technologies."
    level: "undergraduate"
    semesters: ["Fall 2024"]
  - id: "CS 512"
    title: "CS 512 - Ethics of Computing and AI"
    description: "Exploration of benefits and harms of emerging computing technologies"
    level: "graduate"
    semesters: ["Spring 2026"]
  - id: "CS 534"
    title: "CS 534 - Machine Learning"
    description: "Foundations and advanced topics in machine learning and its applications."
    level: "graduate"
    semesters: ["Fall 2026", "Fall 2023", "Fall 2018", "Fall 2017", "Spring 2017"]
  - id: "CS 554"
    title: "CS 554 - Advanced database systems"
    description: "Diving into database internals, query optimization, and modern database paradigms."
    level: "graduate"
    semesters: ["Fall 2025"]
  - id: "CS 584"
    title: "CS 584 - Big Data Analytics"
    description: "Methods and tools for analytics on large-scale datasets."
    level: "graduate"
    semesters: ["Spring 2016"]
---

<div class="row row-cols-1 row-cols-md-2">
  {% for group in page.course_groups %}
  <div class="col mb-4">
    <div class="card h-100 hoverable">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-start">
          <h5 class="card-title mb-1">{{ group.title }}</h5>
            {% if group.level == "graduate" %}
              <span class="badge badge-level badge-level-grad ms-2 flex-shrink-0">G</span>
            {% else %}
              <span class="badge badge-level badge-level-undergrad ms-2 flex-shrink-0">U</span>
            {% endif %}
        </div>
        <p class="card-text text-muted">{{ group.description }}</p>
        <div class="mt-auto pt-2">
          {% for sem in group.semesters %}
            {% assign matched = site.courses | where: "semester", sem %}
            {% assign course_page = nil %}
            {% for c in matched %}
              {% if c.title contains group.id %}
                {% assign course_page = c %}
              {% endif %}
            {% endfor %}
            {% if course_page %}
              <a href="{{ course_page.url | relative_url }}" style="text-decoration: none;"><abbr class="badge rounded" style="background-color: var(--global-theme-color); color: var(--global-card-bg-color); font-weight: normal;">{{ sem }}</abbr></a>
            {% else %}
              <abbr class="badge rounded" style="background-color: var(--global-theme-color); color: var(--global-card-bg-color); font-weight: normal;">{{ sem }}</abbr>
            {% endif %}
          {% endfor %}
        </div>
      </div>
    </div>
  </div>
  {% endfor %}
</div>