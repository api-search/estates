---
api_total: 21
category: Estates
description: FIS (Fidelity National Information Services) is a global leader in financial technology providing
  APIs for core banking, payments, wealth management, and capital markets through the CodeConnect API
  marketplace. APIs connect financial institutions, fintechs, and enterprises to FIS banking and payment
  infrastructure.
estate_rating:
  agent_avg: 15.8
  agent_band: emerging
  agent_native: 0
  agent_raw: 18.3
  agent_ready: 2
  band: emerging
  best: 53.5
  composite_avg: 25.3
  composite_band: thin
  composite_raw: 30.1
  developing: 2
  exemplar: 0
  rating: 21.5
  scored: 4
  spread: 47.2
  strength: 2
  strong: 0
  worst: 6.3
estate_root: null
estate_root_name: null
image: https://codeconnect.fisglobal.com/assets/FIS_codeConnect_logo_white.svg
is_subfamily: false
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 2
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 34.8
    api_count: 2
    api_count_basis: published
    immediate_parent: fis
    name: Payrix
    relationship: acquisition
    score_band: developing
    score_composite: 53.5
    slug: payrix
    source: prose
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 35.3
    api_count: 18
    api_count_basis: published
    immediate_parent: fis
    name: Bond
    relationship: acquisition
    score_band: developing
    score_composite: 51.7
    slug: bond
    source: prose
  label: Developing
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 2.5
    api_count: 0
    api_count_basis: split
    immediate_parent: fis
    name: IntelliMatch
    relationship: acquisition
    score_band: minimal
    score_composite: 8.7
    slug: intellimatch
    source: declared
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.6
    api_count: 1
    api_count_basis: split
    immediate_parent: fis
    name: SunGard Data Systems
    relationship: acquisition
    score_band: minimal
    score_composite: 6.3
    slug: sungard-data-systems
    source: declared
  label: Minimal
  open: false
member_on_network: 4
member_total: 4
members:
- *id001
- *id002
- *id003
- *id004
members_unrated: []
name: FIS Global
overview: 'FIS Global publishes its API surface across 4 provider profiles indexed on the APIs.io network,
  of which 4 carry a rating. The rated members span 47.2 points, from 53.5 down to 6.3.


  Its highest-rated surfaces are Payrix, Bond, IntelliMatch, SunGard Data Systems.'
parent_provider: fis
permalink: /estates/fis/
slug: fis
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/fis/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Banking
- Core Banking
- Financial Services
- Payments
- Fintech
title: FIS Global
---
