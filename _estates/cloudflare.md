---
api_total: 7
category: Estates
description: Cloudflare is a connectivity cloud company whose global network makes everything connected
  to the Internet secure, private, fast, and reliable. It offers CDN, DNS, DDoS protection, WAF, and Zero
  Trust (Cloudflare One) security services alongside a developer platform for building on its edge, including
  Workers serverless compute, KV, R2 object storage, D1, Durable Objects, Workers AI, and AI Gateway,
  all managed through the Cloudflare REST API at api.cloudflare.com, a GraphQL Analytics API, SDKs, Terraform,
  the Wrangler CLI, and remote MCP servers for AI agents.
estate_rating:
  agent_avg: 16.2
  agent_band: emerging
  agent_native: 0
  agent_raw: 18.5
  agent_ready: 1
  band: emerging
  best: 37.7
  composite_avg: 22.4
  composite_band: emerging
  composite_raw: 23.4
  developing: 0
  exemplar: 0
  rating: 19.9
  scored: 5
  spread: 34.5
  strength: 0
  strong: 0
  worst: 3.2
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
    agent_band: agent-ready
    agent_score: 31.1
    api_count: 2
    api_count_basis: published
    immediate_parent: cloudflare
    name: Cloudflare R2
    relationship: product
    score_band: thin
    score_composite: 37.7
    slug: cloudflare-r2
    source: declared
  - &id002
    acquired: null
    agent_band: agent-aware
    agent_score: 16.1
    api_count: 4
    api_count_basis: split
    immediate_parent: cloudflare
    name: PartyKit
    relationship: product
    score_band: thin
    score_composite: 35.0
    slug: partykit
    source: prose
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 26.3
    api_count: 1
    api_count_basis: published
    immediate_parent: cloudflare
    name: Dyte
    relationship: product
    score_band: thin
    score_composite: 28.8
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
    score_composite: 12.1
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
    agent_band: agent-aware
    agent_score: 19.2
    api_count: 0
    api_count_basis: split
    immediate_parent: cloudflare
    name: Nefeli Networks
    relationship: product
    score_band: minimal
    score_composite: 3.2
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
  of which 5 carry a rating. The rated members span 34.5 points, from 37.7 down to 3.2.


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
