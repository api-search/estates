---
api_total: 1
category: Estates
description: A multinational semiconductor company designing high-performance processors, graphics cards,
  and adaptive computing solutions. Competes in data center, gaming, and embedded markets with its Ryzen,
  EPYC, and Radeon product lines.
estate_rating:
  agent_avg: 10.8
  agent_band: emerging
  agent_native: 0
  agent_raw: 6.8
  agent_ready: 0
  band: emerging
  best: 25.2
  composite_avg: 19.0
  composite_band: emerging
  composite_raw: 13.9
  developing: 0
  exemplar: 0
  rating: 15.7
  scored: 3
  spread: 22.0
  strength: 0
  strong: 0
  worst: 3.2
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/amd.png
is_subfamily: false
layout: estate
member_bands:
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id001
    acquired: null
    agent_band: agent-aware
    agent_score: 15.1
    api_count: 0
    api_count_basis: split
    immediate_parent: amd
    name: Xilinx
    relationship: product
    score_band: emerging
    score_composite: 25.2
    slug: xilinx
    source: parent-company-property
  - &id002
    acquired: 2022
    agent_band: agent-aware
    agent_score: 5.3
    api_count: 1
    api_count_basis: split
    immediate_parent: amd
    name: Pensando *
    relationship: acquisition
    score_band: emerging
    score_composite: 13.2
    slug: pensando
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: amd
    name: Mipsology
    relationship: product
    score_band: minimal
    score_composite: 3.2
    slug: mipsology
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
name: AMD
overview: 'AMD publishes its API surface across 3 provider profiles indexed on the APIs.io network, of
  which 3 carry a rating. The rated members span 22.0 points, from 25.2 down to 3.2.


  Its highest-rated surfaces are Xilinx, Pensando *, Mipsology.'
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
