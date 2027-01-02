---
api_total: 16
category: Estates
description: 'LexisNexis Risk Solutions is the risk-data and analytics arm of RELX, headquartered in Alpharetta,
  Georgia, and one of the small number of intermediaries that sit between United States property and casualty
  carriers and the distribution channel. In insurance it does not underwrite risk; it sells the contributory
  databases and scores that carriers rate against — C.L.U.E. Auto claims history, Current Carrier prior-coverage
  verification, Motor Vehicle Records across all fifty states, Driver Discovery undisclosed-driver detection,
  InsurView public-records attributes and VIN Services vehicle data — alongside telematics exchange, data
  prefill, fraud detection, claims and life-insurance underwriting products. Because the United States
  has no federal insurance regulator and no open-insurance mandate, value in this market accrued to exactly
  this layer rather than to the carriers, and LexisNexis Risk reaches its customers through carrier policy-administration
  and rating systems (a Guidewire PolicyCenter marketplace listing for Motor Vehicle Records is the visible
  example) rather than through an open API. Its API posture reflects that: a real first-party developer
  portal exists at developer.lexisnexisrisk.com, built on SwaggerHub Portal, and it publicly enumerates
  six insurance API products with descriptions — but every product page redirects an anonymous visitor
  to a session-expired login screen. No OpenAPI or Swagger definition, no base URL, no scopes, no webhook
  catalog and no Postman collection are published to the open web. Access is contract-first and partner-gated;
  the six entries below are recorded as named, first-party-documented API products whose reference documentation
  is behind authentication.'
estate_rating:
  agent_avg: 13.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 11.4
  agent_ready: 1
  band: emerging
  best: 51.9
  composite_avg: 21.3
  composite_band: emerging
  composite_raw: 21.1
  developing: 1
  exemplar: 0
  rating: 18.0
  scored: 3
  spread: 48.6
  strength: 1
  strong: 0
  worst: 3.3
estate_root: lexisnexis
estate_root_name: LexisNexis
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/apis-json-logo.jpg
is_subfamily: true
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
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
  label: Developing
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id002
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
  - &id003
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
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: LexisNexis Risk Solutions
overview: 'LexisNexis Risk Solutions publishes its API surface across 3 provider profiles indexed on the
  APIs.io network, of which 3 carry a rating. The rated members span 48.6 points, from 51.9 down to 3.3.


  Its highest-rated surfaces are Human API, Emailage, BehavioSec.'
parent_provider: lexisnexis-risk-solutions
permalink: /estates/lexisnexis-risk-solutions/
slug: lexisnexis-risk-solutions
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/lexisnexis-risk-solutions/apis.yml
subfamilies: []
tags:
- Insurance
- United States
- Risk Data
- Property and Casualty
- Underwriting
- Claims
- Life Insurance
- Auto Insurance
- Data Analytics
title: LexisNexis Risk Solutions
---
