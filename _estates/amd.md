---
api_total: 2
category: Estates
description: A multinational semiconductor company designing high-performance processors, graphics cards,
  and adaptive computing solutions. Competes in data center, gaming, and embedded markets with its Ryzen,
  EPYC, and Radeon product lines.
estate_rating:
  agent_avg: 11.4
  agent_band: emerging
  agent_native: 0
  agent_raw: 8.2
  agent_ready: 0
  band: emerging
  best: 28.3
  composite_avg: 18.5
  composite_band: emerging
  composite_raw: 14.8
  developing: 0
  exemplar: 0
  rating: 15.7
  scored: 4
  spread: 24.8
  strength: 0
  strong: 0
  worst: 3.5
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/amd.png
is_subfamily: false
layout: estate
member_bands:
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-aware
    agent_score: 20.0
    api_count: 0
    api_count_basis: split
    immediate_parent: amd
    name: Xilinx
    relationship: product
    score_band: thin
    score_composite: 28.3
    slug: xilinx
    source: parent-company-property
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: agent-aware
    agent_score: 7.7
    api_count: 1
    api_count_basis: split
    immediate_parent: amd
    name: AMD Pensando
    relationship: product
    score_band: emerging
    score_composite: 14.0
    slug: pensando-io
    source: prose
  - &id003
    acquired: 2022
    agent_band: agent-aware
    agent_score: 5.3
    api_count: 1
    api_count_basis: split
    immediate_parent: amd
    name: Pensando *
    relationship: acquisition
    score_band: emerging
    score_composite: 13.6
    slug: pensando
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: amd
    name: Mipsology
    relationship: product
    score_band: minimal
    score_composite: 3.5
    slug: mipsology
    source: parent-company-property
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
name: AMD
overview: 'AMD publishes its API surface across 4 provider profiles indexed on the APIs.io network, of
  which 4 carry a rating. The rated members span 24.8 points, from 28.3 down to 3.5.


  Its highest-rated surfaces are Xilinx, AMD Pensando, Pensando *, Mipsology.'
parent_provider: amd
permalink: /estates/amd/
slug: amd
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/amd/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Semiconductors
- Technology
- Processors
- Graphics
title: AMD
---
