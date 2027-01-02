---
api_total: 14
category: Estates
description: Hewlett Packard Enterprise (HPE) is a global edge-to-cloud technology company providing servers,
  storage, networking, and hybrid cloud services, with HPE GreenLake serving as the unified edge-to-cloud
  platform delivering infrastructure as a service. The HPE GreenLake developer platform exposes OpenAPI
  3.0 REST APIs covering compute, storage, networking, data services, identity, and workspace management,
  all authenticated via OAuth 2.0 client credentials and bearer tokens through a unified global API gateway.
estate_rating:
  agent_avg: 11.7
  agent_band: emerging
  agent_native: 0
  agent_raw: 11.1
  agent_ready: 3
  band: emerging
  best: 60.6
  composite_avg: 18.5
  composite_band: emerging
  composite_raw: 17.7
  developing: 1
  exemplar: 0
  rating: 15.8
  scored: 18
  spread: 60.6
  strength: 5
  strong: 2
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/hpe.png
is_subfamily: false
layout: estate
member_bands:
- band: strong
  blurb: Solid coverage with minor gaps
  count: 2
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 42.0
    api_count: 1
    api_count_basis: published
    immediate_parent: juniper
    name: Mist
    relationship: product
    score_band: strong
    score_composite: 60.6
    slug: mist
    source: parent-company-property
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 45.9
    api_count: 6
    api_count_basis: published
    immediate_parent: hpe
    name: Juniper Networks
    relationship: product
    score_band: strong
    score_composite: 55.6
    slug: juniper
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 44.7
    api_count: 2
    api_count_basis: published
    immediate_parent: juniper
    name: Juniper Mist AI
    relationship: acquisition
    score_band: developing
    score_composite: 51.3
    slug: mist-ai
    source: prose
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 3
  items:
  - &id004
    acquired: 2020
    agent_band: agent-aware
    agent_score: 24.7
    api_count: 1
    api_count_basis: split
    immediate_parent: juniper
    name: 128 Technology
    relationship: acquisition
    score_band: thin
    score_composite: 37.3
    slug: 128-technology
    source: declared
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 22.7
    api_count: 1
    api_count_basis: published
    immediate_parent: hpe
    name: SimpliVity
    relationship: product
    score_band: thin
    score_composite: 32.7
    slug: simplivity
    source: declared
  - &id006
    acquired: null
    agent_band: agent-aware
    agent_score: 17.0
    api_count: 1
    api_count_basis: split
    immediate_parent: hpe
    name: Pachyderm
    relationship: acquisition
    score_band: thin
    score_composite: 29.1
    slug: pachyderm
    source: prose
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id007
    acquired: null
    agent_band: human-only
    agent_score: 2.5
    api_count: 1
    api_count_basis: split
    immediate_parent: hpe
    name: Nimble Storage
    relationship: product
    score_band: emerging
    score_composite: 17.2
    slug: nimble-storage
    source: parent-company-property
  - &id008
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: hpe
    name: 3PAR (HPE 3PAR StoreServ)
    relationship: product
    score_band: emerging
    score_composite: 13.2
    slug: 3par
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 10
  items:
  - &id009
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: juniper
    name: BTI Systems (Juniper)
    relationship: product
    score_band: minimal
    score_composite: 8.0
    slug: bti-systems-juniper
    source: declared
  - &id010
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: CloudPhysics
    relationship: product
    score_band: minimal
    score_composite: 3.1
    slug: cloudphysics
    source: parent-company-property
  - &id011
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: Axis Security
    relationship: acquisition
    score_band: minimal
    score_composite: 3.0
    slug: axis-security
    source: prose
  - &id012
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: Cray
    relationship: product
    score_band: minimal
    score_composite: 2.9
    slug: cray
    source: prose
  - &id013
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: TidalScale
    relationship: acquisition
    score_band: minimal
    score_composite: 2.7
    slug: tidalscale
    source: prose
  - &id014
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: Silicon Graphics
    relationship: acquisition
    score_band: minimal
    score_composite: 1.3
    slug: silicon-graphics
    source: prose
  - &id015
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: juniper
    name: Argon Networks
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: argon
    source: parent-company-property
  - &id016
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: juniper
    name: Peribit
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: peribit
    source: parent-company-property
  - &id017
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: Plexxi
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: plexxi-com
    source: prose
  - &id018
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: SGI (Silicon Graphics)
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: sgi
    source: prose
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id019
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: hpe
    name: Bluedata Software Inc
    relationship: acquisition
    score_band: null
    score_composite: null
    slug: bluedata-software-inc
    source: prose
  label: Unrated
  open: false
member_on_network: 19
member_total: 19
members:
- *id001
- *id002
- *id003
- *id004
- *id005
- *id006
- *id007
- *id008
- *id009
- *id010
- *id011
- *id012
- *id013
- *id014
- *id015
- *id016
- *id017
- *id018
- *id019
members_unrated: []
name: Hewlett Packard Enterprise
overview: 'Hewlett Packard Enterprise publishes its API surface across 19 provider profiles indexed on
  the APIs.io network, of which 19 carry a rating. The rated members span 60.6 points, from 60.6 down
  to 0.0.


  Its highest-rated surfaces are Mist, Juniper Networks, Juniper Mist AI, 128 Technology, SimpliVity.'
parent_provider: hpe
permalink: /estates/hpe/
slug: hpe
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/hpe/apis.yml
subfamilies:
- has_page: true
  member_count: 6
  members:
  - name: Mist
    score_band: strong
    score_composite: 60.6
    slug: mist
  - name: Juniper Mist AI
    score_band: developing
    score_composite: 51.3
    slug: mist-ai
  - name: 128 Technology
    score_band: thin
    score_composite: 37.3
    slug: 128-technology
  - name: BTI Systems (Juniper)
    score_band: minimal
    score_composite: 8.0
    slug: bti-systems-juniper
  - name: Argon Networks
    score_band: minimal
    score_composite: 0.0
    slug: argon
  - name: Peribit
    score_band: minimal
    score_composite: 0.0
    slug: peribit
  name: Juniper Networks
  on_network: true
  permalink: /estates/juniper/
  slug: juniper
subfamily_page_count: 1
tags:
- Cloud
- Edge to Cloud
- Infrastructure-as-a-Service
- Compute
- Storage
- Networking
- Hybrid Cloud
- Enterprise IT
- Data Center
title: Hewlett Packard Enterprise
---
