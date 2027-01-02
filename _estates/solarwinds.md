---
api_total: 2
category: Estates
description: SolarWinds provides a comprehensive suite of APIs enabling programmatic access to its IT
  infrastructure management, monitoring, and observability solutions. These APIs cover database performance
  analysis, network performance monitoring, web help desk, IP address management, network configuration
  management, server and application monitoring, and more, allowing customers to integrate SolarWinds
  capabilities into their own tools and workflows.
estate_rating:
  agent_avg: 13.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 11.4
  agent_ready: 1
  band: emerging
  best: 59.7
  composite_avg: 20.9
  composite_band: emerging
  composite_raw: 19.9
  developing: 0
  exemplar: 0
  rating: 17.7
  scored: 3
  spread: 59.7
  strength: 2
  strong: 1
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://www.solarwinds.com/sites/all/themes/solarwinds_theme/logo.png
is_subfamily: false
layout: estate
member_bands:
- band: strong
  blurb: Solid coverage with minor gaps
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 34.3
    api_count: 1
    api_count_basis: published
    immediate_parent: solarwinds
    name: VividCortex
    relationship: acquisition
    score_band: strong
    score_composite: 59.7
    slug: vividcortex
    source: prose
  label: Strong
  open: true
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: solarwinds
    name: Librato
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: librato
    source: parent-company-property
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: solarwinds
    name: LogicNow
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: logicnow
    source: parent-company-property
  label: Minimal
  open: false
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: SolarWinds
overview: 'SolarWinds publishes its API surface across 3 provider profiles indexed on the APIs.io network,
  of which 3 carry a rating. The rated members span 59.7 points, from 59.7 down to 0.0.


  Its highest-rated surfaces are VividCortex, Librato, LogicNow.'
parent_provider: solarwinds
permalink: /estates/solarwinds/
slug: solarwinds
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/solarwinds/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Application Monitoring
- Database Monitoring
- Infrastructure
- IP Address Management
- IT Management
- ITSM
- Log Management
- Network Monitoring
- Observability
- Monitoring
title: SolarWinds
---
