---
api_total: 0
category: Estates
description: PayPal is a global online payment system that lets individuals and businesses send and receive
  money electronically. PayPal exposes a broad surface of REST APIs covering payments, orders, subscriptions,
  invoicing, payouts, disputes, payment tokens, shipping tracking, transaction reporting, partner referrals,
  payment experience, and webhook notifications.
estate_rating:
  agent_avg: 8.8
  agent_band: minimal
  agent_native: 0
  agent_raw: 0.3
  agent_ready: 0
  band: emerging
  best: 30.8
  composite_avg: 17.7
  composite_band: emerging
  composite_raw: 11.5
  developing: 0
  exemplar: 0
  rating: 14.1
  scored: 3
  spread: 30.8
  strength: 0
  strong: 0
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/paypal.png
is_subfamily: false
layout: estate
member_bands:
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: human-only
    agent_score: 1.0
    api_count: 0
    api_count_basis: split
    immediate_parent: paypal
    name: Venmo
    relationship: product
    score_band: thin
    score_composite: 30.8
    slug: venmo
    source: parent-company-property
  label: Thin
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
    immediate_parent: paypal
    name: iZettle
    relationship: acquisition
    score_band: minimal
    score_composite: 3.6
    slug: izettle
    source: prose
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: paypal
    name: card.io
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: cardio
    source: parent-company-property
  label: Minimal
  open: false
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: PayPal
overview: 'PayPal publishes its API surface across 3 provider profiles indexed on the APIs.io network,
  of which 3 carry a rating. The rated members span 30.8 points, from 30.8 down to 0.0.


  Its highest-rated surfaces are Venmo, iZettle, card.io.'
parent_provider: paypal
permalink: /estates/paypal/
slug: paypal
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/paypal/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- PayPal
- Billing
- Commerce
- Disputes
- Invoices
- Order
- Payments
- Payouts
- Subscription
- Tokens
- Webhook
- Agentic Commerce
title: PayPal
---
