---
api_total: 3
category: Estates
description: 'Schneider Electric is a company surfaced via the API Evangelist harvest backlog (source:
  tag-qc) and added to the network as a stub for full-pipeline profiling.'
estate_rating:
  agent_avg: 12.2
  agent_band: emerging
  agent_native: 0
  agent_raw: 10.6
  agent_ready: 0
  band: emerging
  best: 39.6
  composite_avg: 22.1
  composite_band: emerging
  composite_raw: 22.3
  developing: 1
  exemplar: 0
  rating: 18.1
  scored: 3
  spread: 32.3
  strength: 1
  strong: 0
  worst: 7.3
estate_root: null
estate_root_name: null
image: ''
is_subfamily: false
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-aware
    agent_score: 17.8
    api_count: 2
    api_count_basis: split
    immediate_parent: schneider-electric
    name: AVEVA
    relationship: subsidiary
    score_band: developing
    score_composite: 39.6
    slug: aveva
    source: prose
  label: Developing
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id002
    acquired: null
    agent_band: agent-aware
    agent_score: 13.3
    api_count: 1
    api_count_basis: published
    immediate_parent: schneider-electric
    name: EV Connect
    relationship: product
    score_band: emerging
    score_composite: 19.9
    slug: ev-connect
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.7
    api_count: 0
    api_count_basis: split
    immediate_parent: aveva
    name: OSIsoft
    relationship: product
    score_band: minimal
    score_composite: 7.3
    slug: osisoft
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
name: Schneider Electric
overview: 'Schneider Electric publishes its API surface across 3 provider profiles indexed on the APIs.io
  network, of which 3 carry a rating. The rated members span 32.3 points, from 39.6 down to 7.3.


  Its highest-rated surfaces are AVEVA, EV Connect, OSIsoft.'
parent_provider: schneider-electric
permalink: /estates/schneider-electric/
slug: schneider-electric
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/schneider-electric/apis.yml
subfamilies:
- has_page: false
  member_count: 1
  members:
  - name: OSIsoft
    score_band: minimal
    score_composite: 7.3
    slug: osisoft
  name: AVEVA
  on_network: true
  permalink: /estates/aveva/
  slug: aveva
subfamily_page_count: 0
tags:
- Company
title: Schneider Electric
---
