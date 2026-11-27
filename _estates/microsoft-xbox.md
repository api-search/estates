---
api_total: 55
category: Estates
description: 'Microsoft Xbox provides the game-developer API surface behind the Xbox platform: Xbox services
  (Xbox Live) RESTful endpoints for achievements, profiles, presence, social and multiplayer documented
  in the Microsoft Game Development Kit, and Azure PlayFab, a backend-as-a-service for games with authentication,
  economy, data, leaderboards, matchmaking, multiplayer servers and LiveOps APIs.'
estate_rating:
  agent_avg: 21.6
  agent_band: emerging
  agent_native: 0
  agent_raw: 27.6
  agent_ready: 4
  band: thin
  best: 54.2
  composite_avg: 28.2
  composite_band: thin
  composite_raw: 32.6
  developing: 1
  exemplar: 0
  rating: 25.6
  scored: 7
  spread: 40.5
  strength: 1
  strong: 0
  worst: 13.7
estate_root: microsoft
estate_root_name: Microsoft
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/microsoft-xbox.png
is_subfamily: true
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-aware
    agent_score: 26.4
    api_count: 18
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: PlayFab
    relationship: product
    score_band: developing
    score_composite: 54.2
    slug: playfab
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 5
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 29.8
    api_count: 5
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Blizzard Entertainment
    relationship: product
    score_band: thin
    score_composite: 37.6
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
    score_composite: 33.5
    slug: halo
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 38.2
    api_count: 12
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Battle.net
    relationship: product
    score_band: thin
    score_composite: 31.5
    slug: battle-net
    source: declared
  - &id005
    acquired: 2023
    agent_band: agent-ready
    agent_score: 31.9
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Activision Blizzard
    relationship: acquisition
    score_band: thin
    score_composite: 29.4
    slug: activision-blizzard
    source: declared
  - &id006
    acquired: null
    agent_band: agent-aware
    agent_score: 25.8
    api_count: 14
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Mojang
    relationship: product
    score_band: thin
    score_composite: 28.3
    slug: mojang
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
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
    score_band: emerging
    score_composite: 13.7
    slug: bethesdasoftworks
    source: declared
  label: Emerging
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
  network, of which 7 carry a rating. The rated members span 40.5 points, from 54.2 down to 13.7.


  Its highest-rated surfaces are PlayFab, Blizzard Entertainment, Halo, Battle.net, Activision Blizzard.'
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
