---
api_total: 30
category: Estates
description: Atlassian is a software company that develops collaboration, productivity, and project management
  tools to help teams work more efficiently. Its products are designed to enhance teamwork, streamline
  workflows, and support project tracking across a wide range of industries.
estate_rating:
  agent_avg: 24.4
  agent_band: emerging
  agent_native: 0
  agent_raw: 29.2
  agent_ready: 5
  band: thin
  best: 94.9
  composite_avg: 40.5
  composite_band: developing
  composite_raw: 49.2
  developing: 2
  exemplar: 4
  rating: 34.1
  scored: 11
  spread: 94.9
  strength: 16
  strong: 1
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/atlassian.png
is_subfamily: false
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 4
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 55.4
    api_count: 3
    api_count_basis: published
    immediate_parent: atlassian
    name: Bitbucket
    relationship: acquisition
    score_band: exemplar
    score_composite: 94.9
    slug: bitbucket
    source: declared
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 68.0
    api_count: 5
    api_count_basis: published
    immediate_parent: atlassian
    name: Jira
    relationship: product
    score_band: exemplar
    score_composite: 91.0
    slug: jira
    source: declared
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 56.7
    api_count: 3
    api_count_basis: published
    immediate_parent: atlassian
    name: Confluence
    relationship: product
    score_band: exemplar
    score_composite: 85.2
    slug: confluence
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 53.7
    api_count: 2
    api_count_basis: published
    immediate_parent: atlassian
    name: Atlassian Compass
    relationship: product
    score_band: exemplar
    score_composite: 77.3
    slug: atlassian-compass
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 20.0
    api_count: 1
    api_count_basis: published
    immediate_parent: atlassian
    name: Statuspage
    relationship: product
    score_band: strong
    score_composite: 57.6
    slug: statuspage
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 2
  items:
  - &id006
    acquired: null
    agent_band: agent-ready
    agent_score: 34.3
    api_count: 1
    api_count_basis: published
    immediate_parent: bitbucket
    name: Bitbucket Pipelines
    relationship: product
    score_band: developing
    score_composite: 52.6
    slug: bitbucket-pipelines
    source: declared
  - &id007
    acquired: null
    agent_band: agent-aware
    agent_score: 26.5
    api_count: 12
    api_count_basis: published
    immediate_parent: atlassian
    name: OpsGenie
    relationship: acquisition
    score_band: developing
    score_composite: 49.1
    slug: opsgenie
    source: declared
  label: Developing
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id008
    acquired: null
    agent_band: agent-aware
    agent_score: 6.3
    api_count: 1
    api_count_basis: split
    immediate_parent: atlassian
    name: Optic
    relationship: acquisition
    score_band: emerging
    score_composite: 22.7
    slug: optic
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 3
  items:
  - &id009
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: optic
    name: BIOPTIC
    relationship: product
    score_band: minimal
    score_composite: 8.0
    slug: optic-inc
    source: prose
  - &id010
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: atlassian
    name: Wikidocs
    relationship: acquisition
    score_band: minimal
    score_composite: 2.8
    slug: wikidocs
    source: prose
  - &id011
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 2
    api_count_basis: split
    immediate_parent: atlassian
    name: HipChat
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: hipchat
    source: declared
  label: Minimal
  open: false
member_on_network: 11
member_total: 11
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
members_unrated: []
name: Atlassian
overview: 'Atlassian publishes its API surface across 11 provider profiles indexed on the APIs.io network,
  of which 11 carry a rating. The rated members span 94.9 points, from 94.9 down to 0.0.


  Its highest-rated surfaces are Bitbucket, Jira, Confluence, Atlassian Compass, Statuspage.'
parent_provider: atlassian
permalink: /estates/atlassian/
slug: atlassian
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/atlassian/apis.yml
subfamilies:
- has_page: false
  member_count: 1
  members:
  - name: Bitbucket Pipelines
    score_band: developing
    score_composite: 52.6
    slug: bitbucket-pipelines
  name: Bitbucket
  on_network: true
  permalink: /estates/bitbucket/
  slug: bitbucket
- has_page: false
  member_count: 1
  members:
  - name: BIOPTIC
    score_band: minimal
    score_composite: 8.0
    slug: optic-inc
  name: Optic
  on_network: true
  permalink: /estates/optic/
  slug: optic
subfamily_page_count: 0
tags:
- Code
- Collaboration
- Platform
- Productivity
- Software Development
- Atlassian
- Australia
- A2A
title: Atlassian
---
