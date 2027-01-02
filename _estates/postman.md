---
api_total: 19
category: Estates
description: Postman is the world's leading API platform, used by 35+ million developers to design, build,
  test, document, mock, monitor, and govern APIs across the entire API lifecycle. The platform spans Collections,
  Workspaces, the API Client, Spec Hub, Mock Servers, Monitors, the Postman CLI, Newman, Flows, AI Agent
  Builder, the Postman MCP Server and MCP Generator, API Governance, the Private API Network, Live Collections,
  Insights, and a public Postman API Network with millions of public workspaces.
estate_rating:
  agent_avg: 13.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 12.3
  agent_ready: 1
  band: emerging
  best: 51.3
  composite_avg: 21.6
  composite_band: emerging
  composite_raw: 21.7
  developing: 1
  exemplar: 0
  rating: 18.2
  scored: 6
  spread: 51.3
  strength: 1
  strong: 0
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://www.postman.com/assets/logos/postman-logo-horizontal-orange.svg
is_subfamily: false
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id001
    acquired: 2025
    agent_band: agent-aware
    agent_score: 19.7
    api_count: 13
    api_count_basis: split
    immediate_parent: postman
    name: Liblab
    relationship: acquisition
    score_band: developing
    score_composite: 51.3
    slug: liblab
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id002
    acquired: 2026
    agent_band: agent-ready
    agent_score: 42.5
    api_count: 1
    api_count_basis: published
    immediate_parent: postman
    name: Fern
    relationship: acquisition
    score_band: thin
    score_composite: 35.8
    slug: fern-api
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id003
    acquired: 2023
    agent_band: agent-aware
    agent_score: 11.3
    api_count: 2
    api_count_basis: split
    immediate_parent: postman
    name: Akita Software
    relationship: acquisition
    score_band: emerging
    score_composite: 24.6
    slug: akita-software
    source: declared
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.6
    api_count: 1
    api_count_basis: split
    immediate_parent: postman
    name: Newman
    relationship: product
    score_band: emerging
    score_composite: 14.1
    slug: newman
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id005
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: postman
    name: Postman Echo
    relationship: product
    score_band: minimal
    score_composite: 4.2
    slug: postman-echo
    source: declared
  - &id006
    acquired: 2024
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: published
    immediate_parent: postman
    name: Orbit
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: orbit
    source: declared
  label: Minimal
  open: false
member_on_network: 6
member_total: 6
members:
- *id001
- *id002
- *id003
- *id004
- *id005
- *id006
members_unrated: []
name: Postman
overview: 'Postman publishes its API surface across 6 provider profiles indexed on the APIs.io network,
  of which 6 carry a rating. The rated members span 51.3 points, from 51.3 down to 0.0.


  Its highest-rated surfaces are Liblab, Fern, Akita Software, Newman, Postman Echo.'
parent_provider: postman
permalink: /estates/postman/
slug: postman
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/postman/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Environment
- Flow
- Specification
- Workspace
- Postman
- AI Agent Builder
- AI Agents
- API Catalog
- API Client
- API Design
- API Development
- API Documentation
title: Postman
---
