---
api_total: 4
category: Estates
description: 'RTX Corporation is a leading American aerospace and defense company comprising three market
  businesses: Collins Aerospace, Pratt & Whitney, and Raytheon. Raytheon develops the EAGLE (Enhanced
  Automated Graphical Logistics Environment) software platform for integrated logistics support and logistic
  support analysis across defense programs. RTX BBN Technologies (a Raytheon subsidiary) develops open-source
  software including SPARQL triple stores, NLP frameworks, and TAK ecosystem plugins for government and
  military situational awareness platforms.'
estate_rating:
  agent_avg: 10.2
  agent_band: emerging
  agent_native: 0
  agent_raw: 7.6
  agent_ready: 0
  band: emerging
  best: 35.3
  composite_avg: 16.4
  composite_band: emerging
  composite_raw: 12.7
  developing: 0
  exemplar: 0
  rating: 13.9
  scored: 7
  spread: 32.4
  strength: 0
  strong: 0
  worst: 2.9
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/rtx.png
is_subfamily: false
layout: estate
member_bands:
- band: thin
  blurb: Limited public surface area
  count: 2
  items:
  - &id001
    acquired: null
    agent_band: agent-aware
    agent_score: 28.2
    api_count: 1
    api_count_basis: published
    immediate_parent: united-technologies
    name: Rockwell Collins
    relationship: product
    score_band: thin
    score_composite: 35.3
    slug: rockwell-collins
    source: parent-company-property
  - &id002
    acquired: null
    agent_band: agent-aware
    agent_score: 24.7
    api_count: 3
    api_count_basis: split
    immediate_parent: rtx
    name: United Technologies
    relationship: product
    score_band: thin
    score_composite: 26.8
    slug: united-technologies
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: rtx
    name: Raytheon
    relationship: product
    score_band: emerging
    score_composite: 11.6
    slug: raytheon
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 4
  items:
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: rockwell-collins
    name: B/E Aerospace
    relationship: product
    score_band: minimal
    score_composite: 5.0
    slug: b-e-aerospace
    source: parent-company-property
  - &id005
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: rtx
    name: BBN
    relationship: product
    score_band: minimal
    score_composite: 3.8
    slug: bbn
    source: declared
  - &id006
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: rtx
    name: BBN Technologies
    relationship: subsidiary
    score_band: minimal
    score_composite: 3.8
    slug: bbn-technologies
    source: prose
  - &id007
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: rtx
    name: Pratt & Whitney
    relationship: subsidiary
    score_band: minimal
    score_composite: 2.9
    slug: pratt-and-whitney
    source: prose
  label: Minimal
  open: false
member_on_network: 7
member_total: 7
members:
- *id001
- *id002
- *id003
- *id004
- *id005
- *id006
- *id007
members_unrated: []
name: RTX
overview: 'RTX publishes its API surface across 7 provider profiles indexed on the APIs.io network, of
  which 7 carry a rating. The rated members span 32.4 points, from 35.3 down to 2.9.


  Its highest-rated surfaces are Rockwell Collins, United Technologies, Raytheon, B/E Aerospace, BBN.'
parent_provider: rtx
permalink: /estates/rtx/
slug: rtx
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/rtx/apis.yml
subfamilies:
- has_page: false
  member_count: 2
  members:
  - name: Rockwell Collins
    score_band: thin
    score_composite: 35.3
    slug: rockwell-collins
  - name: B/E Aerospace
    score_band: minimal
    score_composite: 5.0
    slug: b-e-aerospace
  name: United Technologies
  on_network: true
  permalink: /estates/united-technologies/
  slug: united-technologies
subfamily_page_count: 0
tags:
- Defense
- Aerospace
- Government
- Logistics
- Intelligence
- Military
title: RTX
---
