---
api_total: 111
category: Estates
description: Salesforce is a cloud-based customer relationship management (CRM) platform that provides
  a comprehensive suite of enterprise applications for sales, service, marketing, commerce, analytics
  and AI. Its Lightning Platform exposes REST, SOAP, Bulk 2.0, Streaming, GraphQL, Metadata, Tooling and
  gRPC Pub/Sub APIs, alongside the Agentforce agent and models APIs, letting developers query, write and
  subscribe to org data programmatically.
estate_rating:
  agent_avg: 18.1
  agent_band: emerging
  agent_native: 0
  agent_raw: 18.8
  agent_ready: 11
  band: thin
  best: 81.2
  composite_avg: 31.0
  composite_band: thin
  composite_raw: 32.5
  developing: 2
  exemplar: 4
  rating: 25.8
  scored: 31
  spread: 81.2
  strength: 26
  strong: 6
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://www.salesforce.com/content/dam/sfdc-docs/www/logos/logo-salesforce.svg
is_subfamily: false
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 4
  items:
  - &id001
    acquired: 2021
    agent_band: agent-ready
    agent_score: 43.6
    api_count: 32
    api_count_basis: published
    immediate_parent: salesforce
    name: Slack
    relationship: acquisition
    score_band: exemplar
    score_composite: 81.2
    slug: slack
    source: declared
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 40.1
    api_count: 9
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Experience Cloud
    relationship: product
    score_band: exemplar
    score_composite: 70.1
    slug: salesforce-experience-cloud
    source: declared
  - &id003
    acquired: 2010
    agent_band: agent-ready
    agent_score: 50.0
    api_count: 2
    api_count_basis: published
    immediate_parent: salesforce
    name: Heroku
    relationship: acquisition
    score_band: exemplar
    score_composite: 67.9
    slug: heroku
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 41.6
    api_count: 8
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Sales Cloud
    relationship: product
    score_band: exemplar
    score_composite: 67.6
    slug: salesforce-sales-cloud
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 6
  items:
  - &id005
    acquired: 2016
    agent_band: agent-ready
    agent_score: 47.0
    api_count: 18
    api_count_basis: published
    immediate_parent: salesforce
    name: Demandware
    relationship: acquisition
    score_band: strong
    score_composite: 66.0
    slug: demandware
    source: declared
  - &id006
    acquired: null
    agent_band: agent-ready
    agent_score: 52.6
    api_count: 26
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Commerce Cloud
    relationship: product
    score_band: strong
    score_composite: 65.1
    slug: salesforce-commerce-cloud
    source: declared
  - &id007
    acquired: null
    agent_band: agent-ready
    agent_score: 29.0
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Marketing Cloud Account Engagement (Pardot)
    relationship: acquisition
    score_band: strong
    score_composite: 61.7
    slug: pardot
    source: declared
  - &id008
    acquired: 2018
    agent_band: agent-ready
    agent_score: 43.9
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: MuleSoft
    relationship: acquisition
    score_band: strong
    score_composite: 60.2
    slug: mulesoft
    source: declared
  - &id009
    acquired: 2019
    agent_band: agent-ready
    agent_score: 54.4
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Tableau
    relationship: acquisition
    score_band: strong
    score_composite: 56.0
    slug: tableau
    source: declared
  - &id010
    acquired: 2025
    agent_band: agent-ready
    agent_score: 28.9
    api_count: 2
    api_count_basis: published
    immediate_parent: salesforce
    name: Informatica
    relationship: acquisition
    score_band: strong
    score_composite: 54.6
    slug: informatica
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 2
  items:
  - &id011
    acquired: null
    agent_band: agent-aware
    agent_score: 22.3
    api_count: 4
    api_count_basis: split
    immediate_parent: salesforce
    name: Momentum
    relationship: product
    score_band: developing
    score_composite: 50.5
    slug: momentum
    source: prose
  - &id012
    acquired: 2024
    agent_band: agent-aware
    agent_score: 28.3
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Zoomin
    relationship: acquisition
    score_band: developing
    score_composite: 43.0
    slug: zoomin
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 2
  items:
  - &id013
    acquired: null
    agent_band: agent-aware
    agent_score: 12.0
    api_count: 1
    api_count_basis: split
    immediate_parent: salesforce
    name: Lightning Web Components
    relationship: product
    score_band: thin
    score_composite: 37.9
    slug: lightning-web-components
    source: declared
  - &id014
    acquired: 2013
    agent_band: human-only
    agent_score: 3.5
    api_count: 1
    api_count_basis: split
    immediate_parent: demandware
    name: CQuotient
    relationship: acquisition
    score_band: thin
    score_composite: 37.5
    slug: cquotient
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 8
  items:
  - &id015
    acquired: null
    agent_band: agent-ready
    agent_score: 32.0
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Contentful Global
    relationship: product
    score_band: emerging
    score_composite: 23.7
    slug: contentful-global
    source: prose
  - &id016
    acquired: 2024
    agent_band: agent-aware
    agent_score: 19.4
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Own (OwnBackup)
    relationship: acquisition
    score_band: emerging
    score_composite: 23.4
    slug: own-ownbackup
    source: declared
  - &id017
    acquired: 2013
    agent_band: human-only
    agent_score: 3.5
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Exact Target
    relationship: acquisition
    score_band: emerging
    score_composite: 21.1
    slug: exact-target
    source: declared
  - &id018
    acquired: 2012
    agent_band: human-only
    agent_score: 3.5
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Buddy Media
    relationship: acquisition
    score_band: emerging
    score_composite: 19.5
    slug: buddy-media
    source: declared
  - &id019
    acquired: 2023
    agent_band: human-only
    agent_score: 3.5
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: AirKit
    relationship: acquisition
    score_band: emerging
    score_composite: 19.4
    slug: airkit
    source: declared
  - &id020
    acquired: null
    agent_band: human-only
    agent_score: 3.5
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Spindle Technologies
    relationship: acquisition
    score_band: emerging
    score_composite: 19.3
    slug: spindle-technologies
    source: declared
  - &id021
    acquired: null
    agent_band: human-only
    agent_score: 3.5
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Regrello
    relationship: acquisition
    score_band: emerging
    score_composite: 18.9
    slug: regrello
    source: declared
  - &id022
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Moonhub
    relationship: acquihire
    score_band: emerging
    score_composite: 12.6
    slug: moonhub
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 9
  items:
  - &id023
    acquired: 2026
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Cimulate
    relationship: acquisition
    score_band: minimal
    score_composite: 9.4
    slug: cimulate
    source: declared
  - &id024
    acquired: 2025
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Convergence AI
    relationship: acquisition
    score_band: minimal
    score_composite: 7.2
    slug: convergence
    source: declared
  - &id025
    acquired: null
    agent_band: agent-aware
    agent_score: 15.3
    api_count: 0
    api_count_basis: split
    immediate_parent: slack
    name: Screenhero
    relationship: acquisition
    score_band: minimal
    score_composite: 4.1
    slug: screenhero
    source: prose
  - &id026
    acquired: 2024
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Spiff
    relationship: acquisition
    score_band: minimal
    score_composite: 3.9
    slug: spiff
    source: declared
  - &id027
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: informatica
    name: Privitar
    relationship: product
    score_band: minimal
    score_composite: 3.1
    slug: privitar
    source: parent-company-property
  - &id028
    acquired: 2015
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Steelbrick
    relationship: acquisition
    score_band: minimal
    score_composite: 2.7
    slug: steelbrick
    source: declared
  - &id029
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: salesforce
    name: Clockwise
    relationship: acquihire
    score_band: minimal
    score_composite: 0.0
    slug: clockwise
    source: declared
  - &id030
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: informatica
    name: Itemfield
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: itemfield
    source: parent-company-property
  - &id031
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 2
    api_count_basis: split
    immediate_parent: salesforce
    name: PredictionIO
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: predictionio
    source: parent-company-property
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id032
    acquired: 2020
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Vlocity
    relationship: acquisition
    score_band: null
    score_composite: null
    slug: vlocity
    source: declared
  label: Unrated
  open: false
member_on_network: 32
member_total: 32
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
- *id026
- *id027
- *id028
- *id029
- *id030
- *id031
- *id032
members_unrated: []
name: Salesforce
overview: 'Salesforce publishes its API surface across 32 provider profiles indexed on the APIs.io network,
  of which 32 carry a rating. The rated members span 81.2 points, from 81.2 down to 0.0.


  Its highest-rated surfaces are Slack, Salesforce Experience Cloud, Heroku, Salesforce Sales Cloud, Demandware.'
parent_provider: salesforce
permalink: /estates/salesforce/
slug: salesforce
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/salesforce/apis.yml
subfamilies:
- has_page: false
  member_count: 2
  members:
  - name: Privitar
    score_band: minimal
    score_composite: 3.1
    slug: privitar
  - name: Itemfield
    score_band: minimal
    score_composite: 0.0
    slug: itemfield
  name: Informatica
  on_network: true
  permalink: /estates/informatica/
  slug: informatica
- has_page: false
  member_count: 1
  members:
  - name: CQuotient
    score_band: thin
    score_composite: 37.5
    slug: cquotient
  name: Demandware
  on_network: true
  permalink: /estates/demandware/
  slug: demandware
- has_page: false
  member_count: 1
  members:
  - name: Screenhero
    score_band: minimal
    score_composite: 4.1
    slug: screenhero
  name: Slack
  on_network: true
  permalink: /estates/slack/
  slug: slack
subfamily_page_count: 0
tags:
- Fortune 500
- Artificial Intelligence
- Analytics
- Cloud
- Commerce
- CRM
- Customer Service
- Enterprise
- Marketing
- Platform
- Sales
- Salesforce
title: Salesforce
---
