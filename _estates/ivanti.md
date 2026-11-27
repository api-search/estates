---
api_total: 3
category: Estates
description: Ivanti is an IT asset management and security platform providing unified endpoint management,
  patch management, and IT service management. The Ivanti Neurons product family exposes REST APIs across
  People & Devices, MDM, ITSM, and Zero-Trust Access, alongside Endpoint Manager APIs for patch and software
  distribution.
estate_rating:
  agent_avg: 9.4
  agent_band: minimal
  agent_native: 0
  agent_raw: 3.0
  agent_ready: 0
  band: emerging
  best: 37.2
  composite_avg: 19.4
  composite_band: emerging
  composite_raw: 15.1
  developing: 0
  exemplar: 0
  rating: 15.4
  scored: 3
  spread: 34.6
  strength: 0
  strong: 0
  worst: 2.6
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/ivanti.png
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
    agent_score: 8.4
    api_count: 3
    api_count_basis: split
    immediate_parent: ivanti
    name: Pulse
    relationship: product
    score_band: thin
    score_composite: 37.2
    slug: pulse
    source: declared
  label: Thin
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.7
    api_count: 0
    api_count_basis: split
    immediate_parent: ivanti
    name: MobileIron
    relationship: acquisition
    score_band: minimal
    score_composite: 5.4
    slug: mobileiron
    source: prose
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: ivanti
    name: Cherwell Software
    relationship: acquisition
    score_band: minimal
    score_composite: 2.6
    slug: cherwell-software
    source: prose
  label: Minimal
  open: false
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: Ivanti
overview: 'Ivanti publishes its API surface across 3 provider profiles indexed on the APIs.io network,
  of which 3 carry a rating. The rated members span 34.6 points, from 37.2 down to 2.6.


  Its highest-rated surfaces are Pulse, MobileIron, Cherwell Software.'
parent_provider: ivanti
permalink: /estates/ivanti/
slug: ivanti
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/ivanti/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Endpoint Management
- IT Asset Management
- ITSM
- Patch Management
- Mobile Device Management
- Zero Trust
title: Ivanti
---
