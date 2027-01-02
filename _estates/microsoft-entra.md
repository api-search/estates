---
api_total: 14
category: Estates
description: Microsoft Entra (formerly Azure Active Directory) is Microsoft's family of identity and network
  access products, providing authentication, authorization, directory, identity governance, external identities,
  verifiable credentials and secure access services. Its APIs are exposed mainly through Microsoft Graph,
  the Microsoft identity platform (OAuth 2.0 / OpenID Connect) and a hosted MCP server for enterprise
  data.
estate_rating:
  agent_avg: 24.9
  agent_band: emerging
  agent_native: 0
  agent_raw: 43.3
  agent_ready: 3
  band: thin
  best: 85.4
  composite_avg: 42.1
  composite_band: developing
  composite_raw: 76.6
  developing: 0
  exemplar: 3
  rating: 35.2
  scored: 3
  spread: 14.5
  strength: 9
  strong: 0
  worst: 70.9
estate_root: microsoft
estate_root_name: Microsoft
image: https://www.microsoft.com/en-us/security/content/dam/microsoft/final/security/includes/microsoft-entra-logo.svg
is_subfamily: true
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 3
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 59.5
    api_count: 10
    api_count_basis: published
    immediate_parent: microsoft-entra
    name: Microsoft Entra ID (formerly Azure AD)
    relationship: product
    score_band: exemplar
    score_composite: 85.4
    slug: azure-ad
    source: declared
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 37.4
    api_count: 3
    api_count_basis: published
    immediate_parent: microsoft-entra
    name: Microsoft Active Directory
    relationship: product
    score_band: exemplar
    score_composite: 73.5
    slug: active-directory
    source: declared
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 32.9
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-entra
    name: Microsoft Intune
    relationship: product
    score_band: exemplar
    score_composite: 70.9
    slug: microsoft-intune
    source: declared
  label: Exemplar
  open: true
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: Microsoft Entra
overview: 'Microsoft Entra publishes its API surface across 3 provider profiles indexed on the APIs.io
  network, of which 3 carry a rating. The rated members span 14.5 points, from 85.4 down to 70.9.


  Its highest-rated surfaces are Microsoft Entra ID (formerly Azure AD), Microsoft Active Directory, Microsoft
  Intune.'
parent_provider: microsoft-entra
permalink: /estates/microsoft-entra/
slug: microsoft-entra
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/microsoft-entra/apis.yml
subfamilies: []
tags:
- Identity and Access Management
- Authentication
- Azure AD
- Entra
- Identity
- Identity Governance
- Microsoft
- Network Security
- Security
- Zero Trust
- Identity Federation
title: Microsoft Entra
---
