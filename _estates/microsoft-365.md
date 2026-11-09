---
api_total: 186
category: Estates
description: Microsoft 365 is Microsoft's productivity and collaboration suite, including Word, Excel,
  PowerPoint, Outlook, Teams, OneDrive, SharePoint, and OneNote, along with identity, security, and device
  management services. Developers access Microsoft 365 data and intelligence programmatically through
  Microsoft Graph, a unified REST API that exposes users, mail, calendar, files, Teams messages, sites,
  devices, and more across the Microsoft cloud.
estate_rating:
  agent_avg: 22.1
  agent_band: emerging
  agent_native: 0
  agent_raw: 24.1
  agent_ready: 11
  band: thin
  best: 70.6
  composite_avg: 44.5
  composite_band: developing
  composite_raw: 49.4
  developing: 8
  exemplar: 5
  rating: 35.5
  scored: 25
  spread: 52.5
  strength: 33
  strong: 5
  worst: 18.1
estate_root: microsoft
estate_root_name: Microsoft
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/microsoft-365.png
is_subfamily: true
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 5
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 49.5
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Outlook
    relationship: product
    score_band: exemplar
    score_composite: 70.6
    slug: microsoft-outlook
    source: declared
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 37.0
    api_count: 71
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Graph
    relationship: product
    score_band: exemplar
    score_composite: 70.1
    slug: microsoft-graph
    source: declared
  - &id003
    acquired: null
    agent_band: agent-ready
    agent_score: 40.9
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Office 365
    relationship: product
    score_band: exemplar
    score_composite: 69.5
    slug: microsoft-office-365
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 31.8
    api_count: 10
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Office
    relationship: product
    score_band: exemplar
    score_composite: 69.3
    slug: microsoft-office
    source: declared
  - &id005
    acquired: null
    agent_band: agent-ready
    agent_score: 35.0
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Planner
    relationship: product
    score_band: exemplar
    score_composite: 67.0
    slug: microsoft-planner
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 5
  items:
  - &id006
    acquired: null
    agent_band: agent-ready
    agent_score: 40.8
    api_count: 21
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Word
    relationship: product
    score_band: strong
    score_composite: 65.7
    slug: microsoft-word
    source: declared
  - &id007
    acquired: null
    agent_band: agent-ready
    agent_score: 31.4
    api_count: 6
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Exchange
    relationship: product
    score_band: strong
    score_composite: 62.7
    slug: microsoft-exchange
    source: declared
  - &id008
    acquired: null
    agent_band: agent-aware
    agent_score: 20.8
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Visio API
    relationship: product
    score_band: strong
    score_composite: 61.8
    slug: visio
    source: declared
  - &id009
    acquired: null
    agent_band: agent-ready
    agent_score: 34.2
    api_count: 12
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Teams
    relationship: product
    score_band: strong
    score_composite: 59.0
    slug: microsoft-teams
    source: declared
  - &id010
    acquired: null
    agent_band: agent-ready
    agent_score: 35.2
    api_count: 14
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft SharePoint
    relationship: product
    score_band: strong
    score_composite: 58.5
    slug: sharepoint
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 8
  items:
  - &id011
    acquired: null
    agent_band: agent-ready
    agent_score: 29.0
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Excel
    relationship: product
    score_band: developing
    score_composite: 54.2
    slug: microsoft-excel
    source: declared
  - &id012
    acquired: null
    agent_band: agent-aware
    agent_score: 26.5
    api_count: 21
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Project
    relationship: product
    score_band: developing
    score_composite: 53.7
    slug: microsoft-project
    source: declared
  - &id013
    acquired: null
    agent_band: agent-aware
    agent_score: 26.4
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Yammer
    relationship: product
    score_band: developing
    score_composite: 53.5
    slug: microsoft-yammer
    source: declared
  - &id014
    acquired: null
    agent_band: agent-aware
    agent_score: 25.9
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft To Do
    relationship: product
    score_band: developing
    score_composite: 52.8
    slug: microsoft-to-do
    source: declared
  - &id015
    acquired: null
    agent_band: agent-aware
    agent_score: 24.8
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft Bookings
    relationship: product
    score_band: developing
    score_composite: 50.6
    slug: microsoft-bookings
    source: declared
  - &id016
    acquired: null
    agent_band: agent-ready
    agent_score: 29.0
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft 365 Copilot
    relationship: product
    score_band: developing
    score_composite: 50.4
    slug: microsoft-365-copilot
    source: declared
  - &id017
    acquired: null
    agent_band: agent-aware
    agent_score: 27.1
    api_count: 1
    api_count_basis: published
    immediate_parent: microsoft-365
    name: Microsoft OneNote
    relationship: product
    score_band: developing
    score_composite: 50.3
    slug: microsoft-onenote
    source: declared
  - &id018
    acquired: null
    agent_band: agent-aware
    agent_score: 25.2
    api_count: 5
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft OneDrive
    relationship: product
    score_band: developing
    score_composite: 48.3
    slug: microsoft-onedrive
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id019
    acquired: null
    agent_band: agent-aware
    agent_score: 16.1
    api_count: 8
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Access
    relationship: product
    score_band: thin
    score_composite: 37.3
    slug: microsoft-access
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 6
  items:
  - &id020
    acquired: null
    agent_band: human-only
    agent_score: 3.1
    api_count: 1
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Forms
    relationship: product
    score_band: emerging
    score_composite: 24.2
    slug: microsoft-forms
    source: declared
  - &id021
    acquired: null
    agent_band: agent-aware
    agent_score: 5.4
    api_count: 1
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Whiteboard
    relationship: product
    score_band: emerging
    score_composite: 23.8
    slug: microsoft-whiteboard
    source: declared
  - &id022
    acquired: null
    agent_band: human-only
    agent_score: 3.1
    api_count: 1
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Loop
    relationship: product
    score_band: emerging
    score_composite: 23.7
    slug: microsoft-loop
    source: declared
  - &id023
    acquired: null
    agent_band: human-only
    agent_score: 3.1
    api_count: 1
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Stream
    relationship: product
    score_band: emerging
    score_composite: 21.4
    slug: microsoft-stream
    source: declared
  - &id024
    acquired: null
    agent_band: human-only
    agent_score: 0.6
    api_count: 3
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Viva
    relationship: product
    score_band: emerging
    score_composite: 18.7
    slug: microsoft-viva
    source: declared
  - &id025
    acquired: null
    agent_band: human-only
    agent_score: 0.6
    api_count: 1
    api_count_basis: split
    immediate_parent: microsoft-365
    name: Microsoft Sway
    relationship: product
    score_band: emerging
    score_composite: 18.1
    slug: microsoft-sway
    source: declared
  label: Emerging
  open: false
member_on_network: 25
member_total: 25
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
- *id020
- *id021
- *id022
- *id023
- *id024
- *id025
members_unrated: []
name: Microsoft 365
overview: 'Microsoft 365 publishes its API surface across 25 provider profiles indexed on the APIs.io
  network, of which 25 carry a rating. The rated members span 52.5 points, from 70.6 down to 18.1.


  Its highest-rated surfaces are Microsoft Outlook, Microsoft Graph, Microsoft Office 365, Microsoft Office,
  Microsoft Planner.'
parent_provider: microsoft-365
permalink: /estates/microsoft-365/
slug: microsoft-365
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/microsoft-365/apis.yml
subfamilies: []
tags:
- Productivity
- Collaboration
- Email
- Calendar
- File
- Identity
- Microsoft
- Microsoft Graph
title: Microsoft 365
---
