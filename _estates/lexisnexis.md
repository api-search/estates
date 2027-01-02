---
api_total: 25
category: Estates
description: LexisNexis is a global provider of legal, regulatory, and business information and analytics.
  Through the LexisNexis Developer Portal and LexisNexis Risk Solutions, partners can integrate access
  to legal research, fraud detection, identity verification, and risk assessment capabilities into their
  applications. Most LexisNexis APIs are partner-access only and require contractual agreements before
  credentials and OpenAPI specifications are released.
estate_rating:
  agent_avg: 15.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 16.0
  agent_ready: 2
  band: emerging
  best: 51.9
  composite_avg: 23.6
  composite_band: emerging
  composite_raw: 25.5
  developing: 2
  exemplar: 0
  rating: 20.2
  scored: 6
  spread: 48.6
  strength: 2
  strong: 0
  worst: 3.3
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/lexisnexis.png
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
    agent_score: 34.2
    api_count: 15
    api_count_basis: published
    immediate_parent: lexisnexis-risk-solutions
    name: Human API
    relationship: product
    score_band: developing
    score_composite: 51.9
    slug: human-api
    source: parent-company-property
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 45.7
    api_count: 1
    api_count_basis: published
    immediate_parent: lexisnexis
    name: Lex Machina
    relationship: acquisition
    score_band: developing
    score_composite: 39.5
    slug: lex-machina
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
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
    score_composite: 32.7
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
    score_composite: 17.3
    slug: henchman
    source: parent-company-property
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id005
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: lexisnexis-risk-solutions
    name: Emailage
    relationship: product
    score_band: minimal
    score_composite: 8.1
    slug: emailage
    source: prose
  - &id006
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: lexisnexis-risk-solutions
    name: BehavioSec
    relationship: product
    score_band: minimal
    score_composite: 3.3
    slug: behaviosec
    source: parent-company-property
  label: Minimal
  open: false
member_on_network: 6
member_total: 6
members:
- *id001
- *id002
- *id003
- *id004
- *id005
- *id006
members_unrated: []
name: LexisNexis
overview: 'LexisNexis publishes its API surface across 6 provider profiles indexed on the APIs.io network,
  of which 6 carry a rating. The rated members span 48.6 points, from 51.9 down to 3.3.


  Its highest-rated surfaces are Human API, Lex Machina, LexisNexis Risk Solutions, Henchman, Emailage.'
parent_provider: lexisnexis
permalink: /estates/lexisnexis/
slug: lexisnexis
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/lexisnexis/apis.yml
subfamilies:
- has_page: true
  member_count: 3
  members:
  - name: Human API
    score_band: developing
    score_composite: 51.9
    slug: human-api
  - name: Emailage
    score_band: minimal
    score_composite: 8.1
    slug: emailage
  - name: BehavioSec
    score_band: minimal
    score_composite: 3.3
    slug: behaviosec
  name: LexisNexis Risk Solutions
  on_network: true
  permalink: /estates/lexisnexis-risk-solutions/
  slug: lexisnexis-risk-solutions
subfamily_page_count: 1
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
