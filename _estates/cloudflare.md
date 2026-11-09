---
api_total: 7
category: Estates
description: Cloudflare is a global network designed to make everything you connect to the Internet secure,
  private, fast, and reliable.
estate_rating:
  agent_avg: 12.7
  agent_band: emerging
  agent_native: 0
  agent_raw: 13.4
  agent_ready: 0
  band: emerging
  best: 36.3
  composite_avg: 21.7
  composite_band: emerging
  composite_raw: 23.1
  developing: 0
  exemplar: 0
  rating: 18.1
  scored: 5
  spread: 32.5
  strength: 0
  strong: 0
  worst: 3.8
estate_root: null
estate_root_name: null
image: https://www.cloudflare.com/preview.png
is_subfamily: false
layout: estate
member_bands:
- band: thin
  blurb: Limited public surface area
  count: 3
  items:
  - &id001
    acquired: null
    agent_band: agent-aware
    agent_score: 27.7
    api_count: 2
    api_count_basis: published
    immediate_parent: cloudflare
    name: Cloudflare R2
    relationship: product
    score_band: thin
    score_composite: 36.3
    slug: cloudflare-r2
    source: declared
  - &id002
    acquired: null
    agent_band: agent-aware
    agent_score: 15.9
    api_count: 4
    api_count_basis: split
    immediate_parent: cloudflare
    name: PartyKit
    relationship: product
    score_band: thin
    score_composite: 35.9
    slug: partykit
    source: prose
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 19.0
    api_count: 1
    api_count_basis: published
    immediate_parent: cloudflare
    name: Dyte
    relationship: product
    score_band: thin
    score_composite: 28.4
    slug: dyte
    source: parent-company-property
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: cloudflare
    name: VoidZero
    relationship: acquisition
    score_band: emerging
    score_composite: 11.3
    slug: voidzero
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: human-only
    agent_score: 4.5
    api_count: 0
    api_count_basis: split
    immediate_parent: cloudflare
    name: Nefeli Networks
    relationship: product
    score_band: minimal
    score_composite: 3.8
    slug: nefeli-networks
    source: prose
  label: Minimal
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
name: Cloudflare
overview: 'Cloudflare publishes its API surface across 5 provider profiles indexed on the APIs.io network,
  of which 5 carry a rating. The rated members span 32.5 points, from 36.3 down to 3.8.


  Its highest-rated surfaces are Cloudflare R2, PartyKit, Dyte, VoidZero, Nefeli Networks.'
parent_provider: cloudflare
permalink: /estates/cloudflare/
slug: cloudflare
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/cloudflare/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- AI Gateway
- API Gateway
- Artificial Intelligence
- CDN
- Cloud
- Containers
- DDoS Protection
- DNS
- Edge
- Edge Computing
- Object Storage
- Platform
title: Cloudflare
---
