---
api_total: 4
category: Estates
description: Uber is a global technology platform offering transportation, food delivery, and logistics
  services. Its developer platform provides APIs for integrating ride requests, food ordering, on-demand
  delivery, voucher programs, and business travel management into third-party applications. APIs use OAuth
  2.0 authentication with scope-based access controls and support both production and sandbox environments.
estate_rating:
  agent_avg: 21.9
  agent_band: emerging
  agent_native: 0
  agent_raw: 31.9
  agent_ready: 3
  band: thin
  best: 57.0
  composite_avg: 27.0
  composite_band: thin
  composite_raw: 33.9
  developing: 0
  exemplar: 0
  rating: 25.0
  scored: 4
  spread: 48.4
  strength: 2
  strong: 1
  worst: 8.6
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/uber.png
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
    agent_score: 41.6
    api_count: 2
    api_count_basis: published
    immediate_parent: uber
    name: Uber Eats
    relationship: product
    score_band: strong
    score_composite: 57.0
    slug: uber-eats
    source: declared
  label: Strong
  open: true
- band: thin
  blurb: Limited public surface area
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 57.5
    api_count: 1
    api_count_basis: published
    immediate_parent: uber
    name: SpotHero
    relationship: product
    score_band: thin
    score_composite: 35.2
    slug: spothero
    source: parent-company-property
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 28.6
    api_count: 1
    api_count_basis: published
    immediate_parent: uber
    name: Uber Direct
    relationship: product
    score_band: thin
    score_composite: 34.6
    slug: uber-direct
    source: declared
  label: Thin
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
    immediate_parent: uber
    name: Careem
    relationship: acquisition
    score_band: minimal
    score_composite: 8.6
    slug: careem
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
name: Uber
overview: 'Uber publishes its API surface across 4 provider profiles indexed on the APIs.io network, of
  which 4 carry a rating. The rated members span 48.4 points, from 57.0 down to 8.6.


  Its highest-rated surfaces are Uber Eats, SpotHero, Uber Direct, Careem.'
parent_provider: uber
permalink: /estates/uber/
slug: uber
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/uber/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Ride Hailing
- Taxis
- Transportation
- Food Delivery
- Delivery
- Logistics
- Mobility
- Grocery Delivery
- On-Demand Delivery
- Last Mile Delivery
- Consumer App
- E-Commerce
title: Uber
---
