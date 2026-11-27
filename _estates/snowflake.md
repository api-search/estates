---
api_total: 25
category: Estates
description: Snowflake is a cloud-based data platform delivering data warehousing, data lakes, data engineering,
  data science and data application development as a single managed service across AWS, Azure and Google
  Cloud. Its developer surface is a 47-document OpenAPI corpus over /api/v2 covering databases, schemas,
  tables, Iceberg and dynamic tables, warehouses, tasks, pipes, streams, roles and grants, plus a SQL
  API for arbitrary statements and a Cortex family for AI inference, semantic analytics and retrieval.
  Snowflake also serves a SCIM 2.0 identity endpoint, an Apache Iceberg REST Catalog, and an account-hosted
  Model Context Protocol server that exposes Cortex tools to agents under Snowflake RBAC.
estate_rating:
  agent_avg: 14.8
  agent_band: emerging
  agent_native: 1
  agent_raw: 16.2
  agent_ready: 1
  band: emerging
  best: 67.7
  composite_avg: 24.2
  composite_band: emerging
  composite_raw: 26.0
  developing: 0
  exemplar: 1
  rating: 20.4
  scored: 6
  spread: 67.7
  strength: 5
  strong: 1
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://www.snowflake.com/wp-content/themes/snowflake/assets/img/brand-guidelines/logo-sno-blue-example.svg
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
    agent_score: 52.4
    api_count: 1
    api_count_basis: published
    immediate_parent: snowflake
    name: Observe
    relationship: product
    score_band: exemplar
    score_composite: 67.7
    slug: observeinc
    source: x-parent-company
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 1
  items:
  - &id002
    acquired: null
    agent_band: agent-native
    agent_score: 44.1
    api_count: 23
    api_count_basis: split
    immediate_parent: snowflake
    name: Crunchy Data
    relationship: product
    score_band: strong
    score_composite: 55.1
    slug: crunchy-data
    source: x-parent-company
  label: Strong
  open: true
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: snowflake
    name: Datavolo
    relationship: acquisition
    score_band: emerging
    score_composite: 21.9
    slug: datavolo
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 3
  items:
  - &id004
    acquired: null
    agent_band: human-only
    agent_score: 0.6
    api_count: 1
    api_count_basis: split
    immediate_parent: snowflake
    name: TruEra (Snowflake)
    relationship: acquisition
    score_band: minimal
    score_composite: 7.9
    slug: truera
    source: prose
  - &id005
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: snowflake
    name: Ponder
    relationship: acquisition
    score_band: minimal
    score_composite: 3.2
    slug: ponder
    source: prose
  - &id006
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: snowflake
    name: Neeva
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: neeva
    source: prose
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id007
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: snowflake
    name: Sisu Data
    relationship: acquisition
    score_band: null
    score_composite: null
    slug: sisu-data
    source: prose
  label: Unrated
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
name: Snowflake
overview: 'Snowflake publishes its API surface across 7 provider profiles indexed on the APIs.io network,
  of which 7 carry a rating. The rated members span 67.7 points, from 67.7 down to 0.0.


  Its highest-rated surfaces are Observe, Crunchy Data, Datavolo, TruEra (Snowflake), Ponder.'
parent_provider: snowflake
permalink: /estates/snowflake/
slug: snowflake
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/snowflake/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Snowflake
- Data
- Data Warehouse
- Data Lakehouse
- Cloud Data Platform
- Analytics
- Artificial Intelligence
- Data Engineering
- Data Governance
- SQL
- Apache Iceberg
- MCP
title: Snowflake
---
