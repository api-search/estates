---
api_total: 21
category: Estates
description: Collection of APIs for Microsoft Power Platform services including Power Apps, Power Automate,
  Power BI, Copilot Studio, Power Pages, and Dataverse.
estate_rating:
  agent_avg: 21.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 30.2
  agent_ready: 3
  band: thin
  best: 78.3
  composite_avg: 40.2
  composite_band: developing
  composite_raw: 60.2
  developing: 0
  exemplar: 1
  rating: 32.5
  scored: 5
  spread: 40.9
  strength: 9
  strong: 3
  worst: 37.4
estate_root: microsoft
estate_root_name: Microsoft
image: https://powerplatform.microsoft.com/images/power-platform-logo.png
is_subfamily: true
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 30.6
    api_count: 2
    api_count_basis: published
    immediate_parent: power-platform
    name: Power BI
    relationship: product
    score_band: exemplar
    score_composite: 78.3
    slug: power-bi
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 3
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 38.9
    api_count: 1
    api_count_basis: published
    immediate_parent: power-platform
    name: Microsoft Power Apps
    relationship: product
    score_band: strong
    score_composite: 66.0
    slug: microsoft-power-apps
    source: declared
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 34.2
    api_count: 10
    api_count_basis: split
    immediate_parent: power-platform
    name: Microsoft Power Automate
    relationship: product
    score_band: strong
    score_composite: 64.2
    slug: microsoft-power-automate
    source: declared
  - &id004
    acquired: null
    agent_band: agent-aware
    agent_score: 27.7
    api_count: 4
    api_count_basis: split
    immediate_parent: power-platform
    name: Microsoft Power Pages
    relationship: product
    score_band: strong
    score_composite: 55.3
    slug: microsoft-power-pages
    source: declared
  label: Strong
  open: true
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 19.6
    api_count: 4
    api_count_basis: split
    immediate_parent: power-platform
    name: Microsoft Power Virtual Agents
    relationship: product
    score_band: thin
    score_composite: 37.4
    slug: microsoft-power-virtual-agents
    source: declared
  label: Thin
  open: false
member_on_network: 5
member_total: 5
members:
- *id001
- *id002
- *id003
- *id004
- *id005
members_unrated: []
name: Microsoft Power Platform APIs
overview: 'Microsoft Power Platform APIs publishes its API surface across 5 provider profiles indexed
  on the APIs.io network, of which 5 carry a rating. The rated members span 40.9 points, from 78.3 down
  to 37.4.


  Its highest-rated surfaces are Power BI, Microsoft Power Apps, Microsoft Power Automate, Microsoft Power
  Pages, Microsoft Power Virtual Agents.'
parent_provider: power-platform
permalink: /estates/power-platform/
slug: power-platform
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/power-platform/apis.yml
subfamilies: []
tags:
- Business Applications
- Copilot Studio
- Dataverse
- Low-Code
- Microsoft
- No-Code
- Power Pages
- Power Platform
title: Microsoft Power Platform APIs
---
