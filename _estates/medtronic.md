---
api_total: 0
category: Estates
description: Medtronic is a major US corporation and Fortune 1000 company. The Medtronic API provides
  programmatic access to its platform services, data, and integrations for enterprise customers and partners.
estate_rating:
  agent_avg: 7.3
  agent_band: minimal
  agent_native: 0
  agent_raw: 0.0
  agent_ready: 0
  band: emerging
  best: 11.3
  composite_avg: 14.5
  composite_band: emerging
  composite_raw: 5.1
  developing: 0
  exemplar: 0
  rating: 11.6
  scored: 4
  spread: 8.3
  strength: 0
  strong: 0
  worst: 3.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/medtronic.png
is_subfamily: false
layout: estate
member_bands:
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id001
    acquired: '2026-07-16'
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: medtronic
    name: SPR Therapeutics
    relationship: acquisition
    score_band: emerging
    score_composite: 11.3
    slug: spr-therapeutics
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 3
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: medtronic
    name: digitalsurgery
    relationship: product
    score_band: minimal
    score_composite: 3.0
    slug: digitalsurgery
    source: parent-company-property
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: medtronic
    name: Intersect ENT
    relationship: product
    score_band: minimal
    score_composite: 3.0
    slug: intersect-ent
    source: declared
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: medtronic
    name: Kanghui Medical
    relationship: product
    score_band: minimal
    score_composite: 3.0
    slug: kanghui-medical
    source: parent-company-property
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: medtronic
    name: Corventis
    relationship: product
    score_band: null
    score_composite: null
    slug: corventis
    source: parent-company-property
  label: Unrated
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
name: Medtronic
overview: 'Medtronic publishes its API surface across 5 provider profiles indexed on the APIs.io network,
  of which 5 carry a rating. The rated members span 8.3 points, from 11.3 down to 3.0.


  Its highest-rated surfaces are SPR Therapeutics, digitalsurgery, Intersect ENT, Kanghui Medical, Corventis.'
parent_provider: medtronic
permalink: /estates/medtronic/
slug: medtronic
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/medtronic/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Healthcare
- Medical Devices
title: Medtronic
---
