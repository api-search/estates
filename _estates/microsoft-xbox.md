---
api_total: 55
category: Estates
description: 'Microsoft Xbox provides the game-developer API surface behind the Xbox platform: Xbox services
  (Xbox Live) RESTful endpoints for achievements, profiles, presence, social and multiplayer documented
  in the Microsoft Game Development Kit, and Azure PlayFab, a backend-as-a-service for games with authentication,
  economy, data, leaderboards, matchmaking, multiplayer servers and LiveOps APIs.'
estate_rating:
  agent_avg: 22.9
  agent_band: emerging
  agent_native: 0
  agent_raw: 29.4
  agent_ready: 5
  band: thin
  best: 60.0
  composite_avg: 28.2
  composite_band: thin
  composite_raw: 33.0
  developing: 0
  exemplar: 0
  rating: 26.1
  scored: 7
  spread: 50.7
  strength: 2
  strong: 1
  worst: 9.3
estate_root: microsoft
estate_root_name: Microsoft
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/microsoft-xbox.png
is_subfamily: true
layout: estate
member_bands:
- band: strong
  blurb: Solid coverage with minor gaps
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 35.3
    api_count: 18
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: PlayFab
    relationship: product
    score_band: strong
    score_composite: 60.0
    slug: playfab
    source: declared
  label: Strong
  open: true
- band: thin
  blurb: Limited public surface area
  count: 5
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 30.3
    api_count: 5
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Blizzard Entertainment
    relationship: product
    score_band: thin
    score_composite: 38.6
    slug: blizzard-entertainment
    source: declared
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 29.4
    api_count: 4
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Halo
    relationship: product
    score_band: thin
    score_composite: 33.8
    slug: halo
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 39.1
    api_count: 12
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Battle.net
    relationship: product
    score_band: thin
    score_composite: 32.6
    slug: battle-net
    source: declared
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 28.1
    api_count: 14
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Mojang
    relationship: product
    score_band: thin
    score_composite: 28.5
    slug: mojang
    source: declared
  - &id006
    acquired: 2023
    agent_band: agent-ready
    agent_score: 32.3
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Activision Blizzard
    relationship: acquisition
    score_band: thin
    score_composite: 28.3
    slug: activision-blizzard
    source: declared
  label: Thin
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id007
    acquired: null
    agent_band: agent-aware
    agent_score: 11.4
    api_count: 1
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Bethesda Softworks
    relationship: product
    score_band: minimal
    score_composite: 9.3
    slug: bethesdasoftworks
    source: declared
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
name: Microsoft Xbox
overview: 'Microsoft Xbox publishes its API surface across 7 provider profiles indexed on the APIs.io
  network, of which 7 carry a rating. The rated members span 50.7 points, from 60.0 down to 9.3.


  Its highest-rated surfaces are PlayFab, Blizzard Entertainment, Halo, Battle.net, Mojang.'
parent_provider: microsoft-xbox
permalink: /estates/microsoft-xbox/
slug: microsoft-xbox
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/microsoft-xbox/apis.yml
subfamilies: []
tags:
- Gaming
- Microsoft
- PlayFab
- Xbox
- Xbox Live
- Video Games
title: Microsoft Xbox
---
