---
permalink: /committeesandteams/
title: "Steering Committee"
toc: true
toc_label: "Steering Committee"
toc_sticky: true
toc_icon: "calendar"
---
---
The European Summer University in Digital Humanities "Culture and Technology" (ESU DH C&T) is led by a Steering Committee composed of six elected members (staying in charge for two years), a representative of the current and previous host institution, a student representative, and a series of invited ex-officio and honorary members. 

### ESU Steering Committee

{% assign committee_members = site.data.instructors | where: "steering", true | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}
