---
api_total: 24
category: Estates
description: Kong is the AI Connectivity Company. Its platform spans Kong Gateway (the open-source API
  gateway built on NGINX and Lua), Kong Konnect (the SaaS control plane), Kong AI Gateway (LLM, MCP, and
  agent-to-agent traffic governance with semantic caching, token budgeting, and prompt firewalls), Kong
  Agent Gateway, Kong Event Gateway (Kafka-native governance), Kong Mesh (service mesh on Kuma and Envoy),
  Kong MCP Registry (centralized directory of MCP servers and tools for AI agents), Kong Context Mesh,
  and Kong Insomnia (API design and testing). Together they unify governance across APIs, real-time event
  streams, LLM calls, MCP tools, and agent-to-agent communication for the agentic era.
estate_rating:
  agent_avg: 20.4
  agent_band: emerging
  agent_native: 1
  agent_raw: 28.7
  agent_ready: 1
  band: thin
  best: 62.7
  composite_avg: 33.4
  composite_band: thin
  composite_raw: 48.3
  developing: 0
  exemplar: 0
  rating: 28.2
  scored: 4
  spread: 29.0
  strength: 4
  strong: 2
  worst: 33.7
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/kong.png
is_subfamily: false
layout: estate
member_bands:
- band: strong
  blurb: Solid coverage with minor gaps
  count: 2
  items:
  - &id001
    acquired: null
    agent_band: agent-native
    agent_score: 56.2
    api_count: 1
    api_count_basis: published
    immediate_parent: kong
    name: Volcano
    relationship: product
    score_band: strong
    score_composite: 62.7
    slug: volcano-dev
    source: declared
  - &id002
    acquired: 2019
    agent_band: agent-aware
    agent_score: 21.6
    api_count: 1
    api_count_basis: published
    immediate_parent: kong
    name: Insomnia
    relationship: acquisition
    score_band: strong
    score_composite: 59.7
    slug: insomnia
    source: declared
  label: Strong
  open: true
- band: thin
  blurb: Limited public surface area
  count: 2
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 4.8
    api_count: 21
    api_count_basis: split
    immediate_parent: kong
    name: Kong AI Gateway
    relationship: product
    score_band: thin
    score_composite: 37.2
    slug: kong-ai-gateway
    source: declared
  - &id004
    acquired: 2025
    agent_band: agent-ready
    agent_score: 32.0
    api_count: 1
    api_count_basis: published
    immediate_parent: kong
    name: OpenMeter
    relationship: acquisition
    score_band: thin
    score_composite: 33.7
    slug: openmeter
    source: declared
  label: Thin
  open: false
member_on_network: 4
member_total: 4
members:
- *id001
- *id002
- *id003
- *id004
members_unrated: []
name: Kong
overview: 'Kong publishes its API surface across 4 provider profiles indexed on the APIs.io network, of
  which 4 carry a rating. The rated members span 29.0 points, from 62.7 down to 33.7.


  Its highest-rated surfaces are Volcano, Insomnia, Kong AI Gateway, OpenMeter.'
parent_provider: kong
permalink: /estates/kong/
slug: kong
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/kong/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Kong
- API Gateway
- AI Gateway
- AI Connectivity
- Agent Gateway
- Event Gateway
- MCP Registry
- Service Mesh
- LLM
- Kafka
- Konnect
- Open Source
title: Kong
---
