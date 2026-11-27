---
api_total: 19
category: Estates
description: Booking Holdings is the world's leading provider of online travel and related services, operating
  a portfolio of brands including Booking.com, Priceline, Agoda, KAYAK, OpenTable, Rentalcars.com, Rocketmiles,
  FareHarbor, HotelsCombined, Cheapflights, and Momondo. The company connects travelers with accommodations,
  flights, rental cars, restaurant reservations, and travel experiences worldwide.
estate_rating:
  agent_avg: 14.2
  agent_band: emerging
  agent_native: 0
  agent_raw: 16.0
  agent_ready: 1
  band: emerging
  best: 66.6
  composite_avg: 27.4
  composite_band: thin
  composite_raw: 36.2
  developing: 0
  exemplar: 1
  rating: 22.1
  scored: 3
  spread: 47.4
  strength: 3
  strong: 0
  worst: 19.2
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/booking-holdings.png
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
    agent_score: 44.9
    api_count: 17
    api_count_basis: published
    immediate_parent: booking-holdings
    name: Booking.com
    relationship: product
    score_band: exemplar
    score_composite: 66.6
    slug: booking-com
    source: prose
  label: Exemplar
  open: true
- band: emerging
  blurb: Early or largely undocumented
  count: 2
  items:
  - &id002
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: booking-holdings
    name: Kayak
    relationship: product
    score_band: emerging
    score_composite: 22.7
    slug: kayak
    source: prose
  - &id003
    acquired: null
    agent_band: human-only
    agent_score: 3.1
    api_count: 2
    api_count_basis: split
    immediate_parent: booking-holdings
    name: OpenTable
    relationship: acquisition
    score_band: emerging
    score_composite: 19.2
    slug: opentable
    source: prose
  label: Emerging
  open: false
member_on_network: 3
member_total: 3
members:
- *id001
- *id002
- *id003
members_unrated: []
name: Booking Holdings
overview: 'Booking Holdings publishes its API surface across 3 provider profiles indexed on the APIs.io
  network, of which 3 carry a rating. The rated members span 47.4 points, from 66.6 down to 19.2.


  Its highest-rated surfaces are Booking.com, Kayak, OpenTable.'
parent_provider: booking-holdings
permalink: /estates/booking-holdings/
slug: booking-holdings
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/booking-holdings/apis.yml
subfamilies: []
subfamily_page_count: 0
tags:
- Accommodation
- Airlines
- Car Rentals
- Hospitality
- Hotels
- Restaurant
- Travel
title: Booking Holdings
---
