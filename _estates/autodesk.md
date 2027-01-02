---
api_total: 27
category: Estates
description: Autodesk is a global leader in design, engineering, and entertainment software, providing
  cloud-connected platform APIs through Autodesk Platform Services (APS). APS APIs enable developers to
  build applications that access design data, automate workflows, visualize 3D models, manage construction
  projects, create digital twins, and integrate sustainability data across Autodesk's product ecosystem
  including AutoCAD, Revit, Inventor, Maya, BIM 360, and Autodesk Construction Cloud.
estate_rating:
  agent_avg: 13.9
  agent_band: emerging
  agent_native: 0
  agent_raw: 13.9
  agent_ready: 3
  band: emerging
  best: 72.1
  composite_avg: 26.8
  composite_band: thin
  composite_raw: 29.0
  developing: 2
  exemplar: 1
  rating: 21.6
  scored: 12
  spread: 72.1
  strength: 5
  strong: 0
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/autodesk.png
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
    agent_score: 42.6
    api_count: 5
    api_count_basis: published
    immediate_parent: autodesk
    name: Autodesk Construction Cloud
    relationship: product
    score_band: exemplar
    score_composite: 72.1
    slug: autodesk-construction-cloud
    source: declared
  label: Exemplar
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 28.7
    api_count: 2
    api_count_basis: published
    immediate_parent: autodesk
    name: PlanGrid
    relationship: product
    score_band: developing
    score_composite: 47.4
    slug: plangrid
    source: declared
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 3.7
    api_count: 2
    api_count_basis: split
    immediate_parent: autodesk
    name: Autodesk PowerMill
    relationship: product
    score_band: developing
    score_composite: 43.2
    slug: autodesk-powermill
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 4
  items:
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 33.3
    api_count: 8
    api_count_basis: published
    immediate_parent: autodesk
    name: Autodesk Fusion
    relationship: product
    score_band: thin
    score_composite: 36.0
    slug: autodesk-fusion
    source: declared
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 26.1
    api_count: 2
    api_count_basis: published
    immediate_parent: autodesk
    name: Autodesk BIM 360
    relationship: product
    score_band: thin
    score_composite: 35.2
    slug: autodesk-bim360
    source: declared
  - &id006
    acquired: null
    agent_band: agent-aware
    agent_score: 21.0
    api_count: 1
    api_count_basis: published
    immediate_parent: autodesk
    name: Prodsmart
    relationship: product
    score_band: thin
    score_composite: 34.8
    slug: prodsmart
    source: parent-company-property
  - &id007
    acquired: null
    agent_band: agent-aware
    agent_score: 10.6
    api_count: 1
    api_count_basis: split
    immediate_parent: autodesk-construction-cloud
    name: Buildingconnected
    relationship: product
    score_band: thin
    score_composite: 31.5
    slug: buildingconnected
    source: prose
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id008
    acquired: null
    agent_band: human-only
    agent_score: 0.6
    api_count: 5
    api_count_basis: split
    immediate_parent: autodesk
    name: Autodesk Maya
    relationship: product
    score_band: emerging
    score_composite: 22.3
    slug: autodesk-maya
    source: declared
  - &id009
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: autodesk
    name: IrisVR
    relationship: product
    score_band: emerging
    score_composite: 13.8
    slug: irisvr
    source: parent-company-property
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 3
  items:
  - &id010
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: autodesk
    name: Reekoh
    relationship: acquisition
    score_band: minimal
    score_composite: 8.7
    slug: reekoh
    source: prose
  - &id011
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: autodesk
    name: Spacemaker
    relationship: acquisition
    score_band: minimal
    score_composite: 2.7
    slug: spacemaker
    source: prose
  - &id012
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: autodesk
    name: Socialcam
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: socialcam
    source: prose
  label: Minimal
  open: false
member_on_network: 12
member_total: 12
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
members_unrated: []
name: Autodesk
overview: 'Autodesk publishes its API surface across 12 provider profiles indexed on the APIs.io network,
  of which 12 carry a rating. The rated members span 72.1 points, from 72.1 down to 0.0.


  Its highest-rated surfaces are Autodesk Construction Cloud, PlanGrid, Autodesk PowerMill, Autodesk Fusion,
  Autodesk BIM 360.'
parent_provider: autodesk
permalink: /estates/autodesk/
slug: autodesk
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/autodesk/apis.yml
subfamilies:
- has_page: false
  member_count: 1
  members:
  - name: Buildingconnected
    score_band: thin
    score_composite: 31.5
    slug: buildingconnected
  name: Autodesk Construction Cloud
  on_network: true
  permalink: /estates/autodesk-construction-cloud/
  slug: autodesk-construction-cloud
subfamily_page_count: 0
tags:
- Digital Twin
- Autodesk
- Fortune 1000
- 3D Modeling
- Architecture
- BIM
- CAD
- Construction
- Design
- Engineering
- Manufacturing
- Media and Entertainment
title: Autodesk
---
