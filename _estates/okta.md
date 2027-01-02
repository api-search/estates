---
api_total: 7
category: Estates
description: Okta is the workforce identity incumbent — its Identity Cloud platform (also called the Okta
  Workforce Identity Platform) covers Single Sign-On, Adaptive MFA, Universal Directory, Lifecycle Management,
  Identity Governance, Privileged Access, Device Access, Identity Threat Protection, Identity Security
  Posture Management, Access Gateway, and API Access Management. Customer identity is handled by Auth0,
  which Okta acquired in 2021 and now operates as its consumer-facing identity arm. The platform now extends
  to securing AI agents via Okta for AI Agents and the Cross-App Access (XAA) protocol — an emerging OAuth
  profile based on the IETF ID-JAG draft for agent-to-app authorization. The Okta Management API is the
  primary developer surface, with an official MCP server (okta-mcp-server) exposing administrative operations
  to LLM agents under human-in-the-loop confirmation.
estate_rating:
  agent_avg: 13.1
  agent_band: emerging
  agent_native: 0
  agent_raw: 12.2
  agent_ready: 1
  band: emerging
  best: 85.0
  composite_avg: 21.6
  composite_band: emerging
  composite_raw: 21.8
  developing: 0
  exemplar: 1
  rating: 18.2
  scored: 4
  spread: 85.0
  strength: 3
  strong: 0
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/okta.png
is_subfamily: false
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 48.9
    api_count: 5
    api_count_basis: published
    immediate_parent: okta
    name: Auth0
    relationship: product
    score_band: exemplar
    score_composite: 85.0
    slug: auth0
    source: declared
  label: Exemplar
  open: true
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
    immediate_parent: okta
    name: Stormpath
    relationship: acquisition
    score_band: minimal
    score_composite: 2.2
    slug: stormpath
    source: prose
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: okta
    name: atSpoke
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: atspoke
    source: prose
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 2
    api_count_basis: published
    immediate_parent: okta
    name: Azuqua
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: azuqua
    source: parent-company-property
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
name: Okta
overview: 'Okta publishes its API surface across 4 provider profiles indexed on the APIs.io network, of
  which 4 carry a rating. The rated members span 85.0 points, from 85.0 down to 0.0.


  Its highest-rated surfaces are Auth0, Stormpath, atSpoke, Azuqua.'
parent_provider: okta
permalink: /estates/okta/
slug: okta
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/okta/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- SSO
- Okta
- Identity
- Workforce Identity
- Customer Identity
- Authentication
- Authorization
- Multi-Factor Authentication
- Identity Governance
- Privileged Access Management
- AI Agents
- Cross-App Access
title: Okta
---
