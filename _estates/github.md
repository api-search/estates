---
api_total: 19
category: Estates
description: The GitHub REST API allows developers to programmatically interact with GitHub resources
  including repositories, users, organizations, pull requests, issues, and more.
estate_rating:
  agent_avg: 22.7
  agent_band: emerging
  agent_native: 0
  agent_raw: 26.7
  agent_ready: 5
  band: thin
  best: 82.1
  composite_avg: 39.2
  composite_band: thin
  composite_raw: 47.3
  developing: 1
  exemplar: 2
  rating: 32.6
  scored: 11
  spread: 82.1
  strength: 17
  strong: 5
  worst: 0.0
estate_root: microsoft
estate_root_name: Microsoft
image: https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png
is_subfamily: true
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 2
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 55.2
    api_count: 1
    api_count_basis: published
    immediate_parent: github
    name: GitHub Actions
    relationship: product
    score_band: exemplar
    score_composite: 82.1
    slug: github-actions
    source: declared
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 55.7
    api_count: 1
    api_count_basis: published
    immediate_parent: github
    name: GitHub Copilot
    relationship: product
    score_band: exemplar
    score_composite: 73.5
    slug: github-copilot
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 5
  items:
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 27.2
    api_count: 2
    api_count_basis: published
    immediate_parent: github
    name: NuGet
    relationship: product
    score_band: strong
    score_composite: 64.7
    slug: nuget
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 32.7
    api_count: 1
    api_count_basis: published
    immediate_parent: github
    name: GitHub Container Registry
    relationship: product
    score_band: strong
    score_composite: 61.6
    slug: github-container-registry
    source: declared
  - &id005
    acquired: null
    agent_band: agent-ready
    agent_score: 42.0
    api_count: 1
    api_count_basis: published
    immediate_parent: github
    name: GitHub Enterprise
    relationship: product
    score_band: strong
    score_composite: 60.8
    slug: github-enterprise
    source: declared
  - &id006
    acquired: null
    agent_band: agent-ready
    agent_score: 30.9
    api_count: 3
    api_count_basis: published
    immediate_parent: github
    name: npm
    relationship: product
    score_band: strong
    score_composite: 58.6
    slug: npm
    source: declared
  - &id007
    acquired: null
    agent_band: agent-aware
    agent_score: 28.4
    api_count: 8
    api_count_basis: split
    immediate_parent: github
    name: Microsoft Package
    relationship: product
    score_band: strong
    score_composite: 57.1
    slug: microsoft-package
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 1
  items:
  - &id008
    acquired: null
    agent_band: agent-aware
    agent_score: 18.8
    api_count: 1
    api_count_basis: split
    immediate_parent: github
    name: GitHub CLI
    relationship: product
    score_band: developing
    score_composite: 43.1
    slug: github-cli
    source: declared
  label: Developing
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id009
    acquired: null
    agent_band: human-only
    agent_score: 2.5
    api_count: 1
    api_count_basis: split
    immediate_parent: github
    name: GitHub ReadMe Stats
    relationship: product
    score_band: emerging
    score_composite: 18.9
    slug: github-readme-stats
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id010
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: github
    name: Artillery Games
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: artillery-games
    source: parent-company-property
  - &id011
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: github
    name: Lytmus
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: lytmus
    source: parent-company-property
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id012
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: null
    immediate_parent: github
    name: SUPPORT.md
    relationship: product
    score_band: null
    score_composite: null
    slug: support-md
    source: declared
  label: Unrated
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
name: GitHub
overview: 'GitHub publishes its API surface across 12 provider profiles indexed on the APIs.io network,
  of which 12 carry a rating. The rated members span 82.1 points, from 82.1 down to 0.0.


  Its highest-rated surfaces are GitHub Actions, GitHub Copilot, NuGet, GitHub Container Registry, GitHub
  Enterprise.'
parent_provider: github
permalink: /estates/github/
slug: github
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/github/apis.yml
subfamilies: []
tags:
- Code
- Developer Tools
- Pipelines
- Platform
- Software Development
- Version Control
- T1
- GitHub
title: GitHub
---
