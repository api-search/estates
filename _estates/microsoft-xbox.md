---
api_total: 54
category: Estates
description: APIs for Xbox gaming platform including Xbox Live Services and Azure PlayFab backend for
  games.
estate_rating:
  agent_avg: 23.1
  agent_band: emerging
  agent_native: 1
  agent_raw: 32.4
  agent_ready: 3
  band: thin
  best: 51.8
  composite_avg: 28.9
  composite_band: thin
  composite_raw: 36.1
  developing: 1
  exemplar: 0
  rating: 26.6
  scored: 6
  spread: 23.9
  strength: 1
  strong: 0
  worst: 27.9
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
    agent_score: 22.0
    api_count: 18
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: PlayFab
    relationship: product
    score_band: developing
    score_composite: 51.8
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
    agent_score: 33.3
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
    agent_band: agent-aware
    agent_score: 26.1
    api_count: 4
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Halo
    relationship: product
    score_band: thin
    score_composite: 33.1
    slug: halo
    source: declared
  - &id004
    acquired: 2023
    agent_band: agent-ready
    agent_score: 40.0
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-xbox
    name: Activision Blizzard
    relationship: acquisition
    score_band: thin
    score_composite: 33.0
    slug: activision-blizzard
    source: declared
  - &id005
    acquired: null
    agent_band: agent-native
    agent_score: 41.8
    api_count: 12
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Battle.net
    relationship: product
    score_band: thin
    score_composite: 32.4
    slug: battle-net
    source: declared
  - &id006
    acquired: null
    agent_band: agent-ready
    agent_score: 31.0
    api_count: 14
    api_count_basis: split
    immediate_parent: microsoft-xbox
    name: Mojang
    relationship: product
    score_band: thin
    score_composite: 27.9
    slug: mojang
    source: declared
  label: Thin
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
name: Microsoft Xbox
overview: 'Microsoft Xbox publishes its API surface across 6 provider profiles indexed on the APIs.io
  network, of which 6 carry a rating. The rated members span 23.9 points, from 51.8 down to 27.9.


  Its highest-rated surfaces are PlayFab, Blizzard Entertainment, Halo, Activision Blizzard, Battle.net.'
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
