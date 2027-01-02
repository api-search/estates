---
api_total: 2
category: Estates
description: Perforce Software provides enterprise DevOps tools that enable organizations to manage code,
  digital assets, testing, data, and infrastructure at scale. Its product portfolio includes the P4 version
  control platform, IP lifecycle management, autonomous testing, data automation, and infrastructure automation
  solutions for global development and design teams.
estate_rating:
  agent_avg: 12.9
  agent_band: emerging
  agent_native: 0
  agent_raw: 11.3
  agent_ready: 1
  band: emerging
  best: 50.0
  composite_avg: 21.4
  composite_band: emerging
  composite_raw: 21.4
  developing: 1
  exemplar: 0
  rating: 18.0
  scored: 3
  spread: 46.8
  strength: 1
  strong: 0
  worst: 3.2
estate_root: null
estate_root_name: null
image: https://www.perforce.com/sites/default/files/perforce-logo.png
is_subfamily: false
layout: estate
member_bands:
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 33.9
    api_count: 2
    api_count_basis: published
    immediate_parent: perforce
    name: Delphix
    relationship: product
    score_band: developing
    score_composite: 50.0
    slug: delphix
    source: prose
  label: Developing
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: perforce
    name: Rogue Wave Software
    relationship: product
    score_band: minimal
    score_composite: 11.0
    slug: roguewave-com
    source: prose
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: perforce
    name: Rogue Wave Software
    relationship: acquisition
    score_band: minimal
    score_composite: 3.2
    slug: rogue-wave-software
    source: prose
  label: Minimal
  open: false
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: Perforce
overview: 'Perforce publishes its API surface across 3 provider profiles indexed on the APIs.io network,
  of which 3 carry a rating. The rated members span 46.8 points, from 50.0 down to 3.2.


  Its highest-rated surfaces are Delphix, Rogue Wave Software, Rogue Wave Software.'
parent_provider: perforce
permalink: /estates/perforce/
slug: perforce
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/perforce/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Version Control
- Project Management
- Automation
- DevOps
- REST API
title: Perforce
---
