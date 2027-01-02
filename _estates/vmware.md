---
api_total: 271
category: Estates
description: Collection of VMware APIs for cloud infrastructure, virtualization, and management solutions
  including vSphere, NSX, vCloud Director, Tanzu, and Aria operations.
estate_rating:
  agent_avg: 11.2
  agent_band: emerging
  agent_native: 1
  agent_raw: 10.2
  agent_ready: 1
  band: emerging
  best: 61.6
  composite_avg: 17.5
  composite_band: emerging
  composite_raw: 16.0
  developing: 0
  exemplar: 0
  rating: 15.0
  scored: 13
  spread: 61.6
  strength: 2
  strong: 1
  worst: 0.0
estate_root: broadcom
estate_root_name: Broadcom
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/vmware.png
is_subfamily: true
layout: estate
member_bands:
- band: strong
  blurb: Solid coverage with minor gaps
  count: 1
  items:
  - &id001
    acquired: 2018
    agent_band: agent-ready
    agent_score: 43.0
    api_count: 8
    api_count_basis: split
    immediate_parent: vmware
    name: CloudHealth
    relationship: acquisition
    score_band: strong
    score_composite: 61.6
    slug: cloudhealth
    source: declared
  label: Strong
  open: true
- band: thin
  blurb: Limited public surface area
  count: 3
  items:
  - &id002
    acquired: 2019
    agent_band: agent-native
    agent_score: 39.3
    api_count: 258
    api_count_basis: published
    immediate_parent: vmware
    name: AVI Networks
    relationship: acquisition
    score_band: thin
    score_composite: 36.9
    slug: avi-networks
    source: declared
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 26.2
    api_count: 2
    api_count_basis: published
    immediate_parent: vmware
    name: VMware Tanzu
    relationship: product
    score_band: thin
    score_composite: 36.8
    slug: vmware-tanzu
    source: declared
  - &id004
    acquired: 2019
    agent_band: agent-aware
    agent_score: 18.0
    api_count: 2
    api_count_basis: split
    immediate_parent: vmware
    name: Carbon Black
    relationship: acquisition
    score_band: thin
    score_composite: 33.7
    slug: carbon-black
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id005
    acquired: 2020
    agent_band: agent-aware
    agent_score: 6.3
    api_count: 1
    api_count_basis: split
    immediate_parent: vmware
    name: Lastline
    relationship: acquisition
    score_band: emerging
    score_composite: 23.6
    slug: lastline
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 8
  items:
  - &id006
    acquired: 2009
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: SpringSource
    relationship: acquisition
    score_band: minimal
    score_composite: 9.4
    slug: springsource
    source: declared
  - &id007
    acquired: 2020
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: Octarine
    relationship: acquisition
    score_band: minimal
    score_composite: 3.2
    slug: octarine
    source: declared
  - &id008
    acquired: 2012
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: Nicira Networks
    relationship: acquisition
    score_band: minimal
    score_composite: 2.8
    slug: nicira-networks
    source: declared
  - &id009
    acquired: 2017
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: Apteligent
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: apteligent
    source: declared
  - &id010
    acquired: 2016
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: carbon-black
    name: Confer Technologies
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: confer
    source: declared
  - &id011
    acquired: 2020
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: Datrium
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: datrium
    source: declared
  - &id012
    acquired: 2018
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: Heptio
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: heptio
    source: declared
  - &id013
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: vmware
    name: Pivotal Software
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: pivotal
    source: prose
  label: Minimal
  open: false
member_on_network: 13
member_total: 13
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
members_unrated: []
name: VMware
overview: 'VMware publishes its API surface across 13 provider profiles indexed on the APIs.io network,
  of which 13 carry a rating. The rated members span 61.6 points, from 61.6 down to 0.0.


  Its highest-rated surfaces are CloudHealth, AVI Networks, VMware Tanzu, Carbon Black, Lastline.'
parent_provider: vmware
permalink: /estates/vmware/
slug: vmware
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/vmware/apis.yml
subfamilies:
- has_page: false
  member_count: 1
  members:
  - name: Confer Technologies
    score_band: minimal
    score_composite: 0.0
    slug: confer
  name: Carbon Black
  on_network: true
  permalink: /estates/carbon-black/
  slug: carbon-black
tags:
- Cloud Computing
- Container Management
- Hybrid Cloud
- Infrastructure
- Virtualization
- VMware
- Data Center
title: VMware
---
