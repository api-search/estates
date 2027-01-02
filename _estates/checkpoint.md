---
api_total: 25
category: Estates
description: Check Point Software Technologies is a global cybersecurity vendor providing network, cloud,
  endpoint, mobile, and email security through its Quantum, CloudGuard, and Harmony product families.
  Check Point exposes a wide range of REST APIs for security automation, including the Smart-1 Management
  API, Gaia OS API, CloudGuard cloud security posture API, Identity Awareness API, Spark and Zero Touch
  device management APIs, Harmony Email and Collaboration API, Threat Hunting (TH) API, and CloudGuard
  WAF API.
estate_rating:
  agent_avg: 17.8
  agent_band: emerging
  agent_native: 0
  agent_raw: 21.6
  agent_ready: 1
  band: emerging
  best: 47.7
  composite_avg: 25.5
  composite_band: thin
  composite_raw: 29.5
  developing: 2
  exemplar: 0
  rating: 22.4
  scored: 5
  spread: 44.5
  strength: 2
  strong: 0
  worst: 3.2
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/checkpoint.png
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
    agent_score: 32.6
    api_count: 23
    api_count_basis: published
    immediate_parent: checkpoint
    name: CloudGuard
    relationship: product
    score_band: developing
    score_composite: 47.7
    slug: cloudguard
    source: declared
  - &id002
    acquired: 2018
    agent_band: agent-aware
    agent_score: 28.0
    api_count: 1
    api_count_basis: published
    immediate_parent: checkpoint
    name: Dome9
    relationship: acquisition
    score_band: developing
    score_composite: 44.1
    slug: dome9
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 28.3
    api_count: 1
    api_count_basis: published
    immediate_parent: checkpoint
    name: Perimeter 81
    relationship: product
    score_band: thin
    score_composite: 29.7
    slug: perimeter-81
    source: parent-company-property
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id004
    acquired: null
    agent_band: agent-aware
    agent_score: 19.3
    api_count: 0
    api_count_basis: split
    immediate_parent: checkpoint
    name: Spectral
    relationship: acquisition
    score_band: emerging
    score_composite: 22.9
    slug: spectralops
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
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: checkpoint
    name: Veriti.ai
    relationship: acquisition
    score_band: minimal
    score_composite: 3.2
    slug: veritiai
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
name: Check Point
overview: 'Check Point publishes its API surface across 5 provider profiles indexed on the APIs.io network,
  of which 5 carry a rating. The rated members span 44.5 points, from 47.7 down to 3.2.


  Its highest-rated surfaces are CloudGuard, Dome9, Perimeter 81, Spectral, Veriti.ai.'
parent_provider: checkpoint
permalink: /estates/checkpoint/
slug: checkpoint
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/checkpoint/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Cloud Security
- Cybersecurity
- Endpoint Security
- Firewall
- Identity Awareness
- Mobile Security
- Network Security
- Security
- Threat Prevention
- WAF
title: Check Point
---
