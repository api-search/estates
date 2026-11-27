---
api_total: 24
category: Estates
description: LexisNexis is a global provider of legal, regulatory, and business information and analytics.
  Through the LexisNexis Developer Portal and LexisNexis Risk Solutions, partners can integrate access
  to legal research, fraud detection, identity verification, and risk assessment capabilities into their
  applications. Most LexisNexis APIs are partner-access only and require contractual agreements before
  credentials and OpenAPI specifications are released.
estate_rating:
  agent_avg: 16.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 18.9
  agent_ready: 2
  band: emerging
  best: 53.4
  composite_avg: 25.8
  composite_band: thin
  composite_raw: 29.5
  developing: 1
  exemplar: 0
  rating: 21.9
  scored: 5
  spread: 50.5
  strength: 1
  strong: 0
  worst: 2.9
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/lexisnexis.png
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
    agent_score: 32.8
    api_count: 15
    api_count_basis: published
    immediate_parent: lexisnexis-risk-solutions
    name: Human API
    relationship: product
    score_band: developing
    score_composite: 53.4
    slug: human-api
    source: parent-company-property
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 45.7
    api_count: 1
    api_count_basis: published
    immediate_parent: lexisnexis
    name: Lex Machina
    relationship: acquisition
    score_band: thin
    score_composite: 37.6
    slug: lex-machina
    source: declared
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 2.5
    api_count: 7
    api_count_basis: split
    immediate_parent: lexisnexis
    name: LexisNexis Risk Solutions
    relationship: product
    score_band: thin
    score_composite: 37.4
    slug: lexisnexis-risk-solutions
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id004
    acquired: null
    agent_band: agent-aware
    agent_score: 13.3
    api_count: 1
    api_count_basis: published
    immediate_parent: lexisnexis
    name: Henchman
    relationship: product
    score_band: emerging
    score_composite: 16.1
    slug: henchman
    source: parent-company-property
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: lexisnexis-risk-solutions
    name: BehavioSec
    relationship: product
    score_band: minimal
    score_composite: 2.9
    slug: behaviosec
    source: parent-company-property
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
name: LexisNexis
overview: 'LexisNexis publishes its API surface across 5 provider profiles indexed on the APIs.io network,
  of which 5 carry a rating. The rated members span 50.5 points, from 53.4 down to 2.9.


  Its highest-rated surfaces are Human API, Lex Machina, LexisNexis Risk Solutions, Henchman, BehavioSec.'
parent_provider: lexisnexis
permalink: /estates/lexisnexis/
slug: lexisnexis
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/lexisnexis/apis.yml
subfamilies:
- has_page: false
  member_count: 2
  members:
  - name: Human API
    score_band: developing
    score_composite: 53.4
    slug: human-api
  - name: BehavioSec
    score_band: minimal
    score_composite: 2.9
    slug: behaviosec
  name: LexisNexis Risk Solutions
  on_network: true
  permalink: /estates/lexisnexis-risk-solutions/
  slug: lexisnexis-risk-solutions
subfamily_page_count: 0
tags:
- Legal
- Risk Management
- Identity Verification
- Fraud Prevention
- Compliance
- Analytics
- Data
title: LexisNexis
---
