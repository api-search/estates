---
api_total: 2
category: Estates
description: BILL (formerly Bill.com) is a cloud-based financial operations platform for small and midsize
  businesses that automates accounts payable, accounts receivable, and spend & expense management. The
  BILL API Platform exposes these workflows through the BILL v3 REST API and embeddable BILL Elements
  UI components, enabling partners and ERPs to integrate bill capture, approvals, payments, and real-time
  event notifications via webhooks. The API uses session-based authentication with API keys and developer
  keys against production and sandbox gateways.
estate_rating:
  agent_avg: 14.4
  agent_band: emerging
  agent_native: 1
  agent_raw: 18.6
  agent_ready: 0
  band: emerging
  best: 66.6
  composite_avg: 23.5
  composite_band: emerging
  composite_raw: 29.1
  developing: 0
  exemplar: 1
  rating: 19.9
  scored: 3
  spread: 63.2
  strength: 3
  strong: 0
  worst: 3.4
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/bill.png
is_subfamily: false
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-native
    agent_score: 55.7
    api_count: 2
    api_count_basis: published
    immediate_parent: bill
    name: Divvy
    relationship: product
    score_band: exemplar
    score_composite: 66.6
    slug: divvy
    source: declared
  label: Exemplar
  open: true
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: bill
    name: Invoice2go
    relationship: product
    score_band: emerging
    score_composite: 17.4
    slug: invoice2go
    source: parent-company-property
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 1
  items:
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: bill
    name: Finmark
    relationship: acquisition
    score_band: minimal
    score_composite: 3.4
    slug: finmark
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
name: BILL
overview: 'BILL publishes its API surface across 3 provider profiles indexed on the APIs.io network, of
  which 3 carry a rating. The rated members span 63.2 points, from 66.6 down to 3.4.


  Its highest-rated surfaces are Divvy, Invoice2go, Finmark.'
parent_provider: bill
permalink: /estates/bill/
slug: bill
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/bill/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Accounts Payable
- Accounts Receivable
- Spend Management
- Expense Management
- Payments
- Bill Pay
- Financial Operations
- Fintech
- Accounting
title: BILL
---
