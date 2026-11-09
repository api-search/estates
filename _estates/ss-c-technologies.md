---
api_total: 2
category: Estates
description: 'SS&C Technologies Holdings (NASDAQ: SSNC) is a global provider of financial-services and
  healthcare software and outsourcing, headquartered in Windsor, Connecticut, operating under brands including
  SS&C Advent, SS&C Eze, SS&C GlobeOp, SS&C GIDS, SS&C Intralinks, SS&C Black Diamond, SS&C Algorithmics
  and SS&C Blue Prism. Most of the API surface is client-gated: the corporate SS&C APIM developer portal
  at developer.ssctech.com and the Black Diamond developer portal both require an account, and access
  is requested through a client relationship manager. The substantial public exception is SS&C Eze EMS
  xAPI, whose machine-readable contract SS&C Eze publishes openly on GitHub as three proto3 files — 64
  gRPC RPCs across MarketDataService, SubmitOrderService and UtilityServices — alongside a matching REST
  projection described by a live OpenAPI 3.0.4 document with 73 operations covering order submission and
  amendment, pair and basket orders, allocations and trade reports, real-time and historical market data,
  and intraday balances, positions and activity.'
estate_rating:
  agent_avg: 10.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 7.7
  agent_ready: 1
  band: emerging
  best: 52.3
  composite_avg: 19.9
  composite_band: emerging
  composite_raw: 19.6
  developing: 1
  exemplar: 0
  rating: 15.9
  scored: 4
  spread: 50.2
  strength: 1
  strong: 0
  worst: 2.1
estate_root: null
estate_root_name: null
image: https://www.ssctech.com/hubfs/website/logos/ssc_logo_1200x630.png
is_subfamily: false
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 30.8
    api_count: 1
    api_count_basis: published
    immediate_parent: ss-c-technologies
    name: Blue Prism
    relationship: acquisition
    score_band: developing
    score_composite: 52.3
    slug: blue-prism
    source: prose
  label: Developing
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: ss-c-technologies
    name: SS&C Geneva
    relationship: product
    score_band: emerging
    score_composite: 13.1
    slug: ssc-geneva
    source: declared
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: ss-c-technologies
    name: Calastone
    relationship: subsidiary
    score_band: emerging
    score_composite: 11.0
    slug: calastone
    source: prose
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
    immediate_parent: ss-c-technologies
    name: DST Systems
    relationship: acquisition
    score_band: minimal
    score_composite: 2.1
    slug: dst-systems
    source: prose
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
name: SS&C Technologies
overview: 'SS&C Technologies publishes its API surface across 4 provider profiles indexed on the APIs.io
  network, of which 4 carry a rating. The rated members span 50.2 points, from 52.3 down to 2.1.


  Its highest-rated surfaces are Blue Prism, SS&C Geneva, Calastone, DST Systems.'
parent_provider: ss-c-technologies
permalink: /estates/ss-c-technologies/
slug: ss-c-technologies
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/ss-c-technologies/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Financial Services
- Investment Management
- Fund Administration
- Wealth Management
- Execution Management
- Order Management
- Market Data
- Trading
- gRPC
- Enterprise Software
title: SS&C Technologies
---
