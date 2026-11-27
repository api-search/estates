---
api_total: 68
category: Estates
description: Salesforce is a cloud-based customer relationship management (CRM) platform that provides
  a comprehensive suite of enterprise applications for sales, service, marketing, commerce, analytics
  and AI. Its Lightning Platform exposes REST, SOAP, Bulk 2.0, Streaming, GraphQL, Metadata, Tooling and
  gRPC Pub/Sub APIs, alongside the Agentforce agent and models APIs, letting developers query, write and
  subscribe to org data programmatically.
estate_rating:
  agent_avg: 14.5
  agent_band: emerging
  agent_native: 1
  agent_raw: 14.7
  agent_ready: 8
  band: emerging
  best: 74.4
  composite_avg: 25.3
  composite_band: thin
  composite_raw: 25.8
  developing: 5
  exemplar: 2
  rating: 21.0
  scored: 32
  spread: 74.4
  strength: 19
  strong: 4
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://www.salesforce.com/content/dam/sfdc-docs/www/logos/logo-salesforce.svg
is_subfamily: false
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 2
  items:
  - &id001
    acquired: 2021
    agent_band: agent-ready
    agent_score: 38.3
    api_count: 32
    api_count_basis: published
    immediate_parent: salesforce
    name: Slack
    relationship: acquisition
    score_band: exemplar
    score_composite: 74.4
    slug: slack
    source: declared
  - &id002
    acquired: null
    agent_band: agent-native
    agent_score: 50.0
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Service Cloud APIs
    relationship: product
    score_band: exemplar
    score_composite: 70.3
    slug: service-cloud
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 4
  items:
  - &id003
    acquired: 2025
    agent_band: agent-ready
    agent_score: 49.1
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Informatica
    relationship: acquisition
    score_band: strong
    score_composite: 61.4
    slug: informatica
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 34.7
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Marketing Cloud Account Engagement (Pardot)
    relationship: acquisition
    score_band: strong
    score_composite: 60.7
    slug: pardot
    source: declared
  - &id005
    acquired: null
    agent_band: agent-ready
    agent_score: 34.3
    api_count: 9
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Experience Cloud
    relationship: product
    score_band: strong
    score_composite: 59.5
    slug: salesforce-experience-cloud
    source: declared
  - &id006
    acquired: null
    agent_band: agent-ready
    agent_score: 30.9
    api_count: 8
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Sales Cloud
    relationship: product
    score_band: strong
    score_composite: 56.2
    slug: salesforce-sales-cloud
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 5
  items:
  - &id007
    acquired: 2018
    agent_band: agent-ready
    agent_score: 44.3
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: MuleSoft
    relationship: acquisition
    score_band: developing
    score_composite: 53.8
    slug: mulesoft
    source: declared
  - &id008
    acquired: 2019
    agent_band: agent-ready
    agent_score: 55.0
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Tableau
    relationship: acquisition
    score_band: developing
    score_composite: 49.9
    slug: tableau
    source: declared
  - &id009
    acquired: null
    agent_band: agent-aware
    agent_score: 24.0
    api_count: 5
    api_count_basis: split
    immediate_parent: salesforce
    name: Momentum
    relationship: product
    score_band: developing
    score_composite: 47.6
    slug: momentum
    source: prose
  - &id010
    acquired: 2010
    agent_band: agent-aware
    agent_score: 21.2
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Heroku
    relationship: acquisition
    score_band: developing
    score_composite: 45.5
    slug: heroku
    source: declared
  - &id011
    acquired: 2016
    agent_band: agent-aware
    agent_score: 9.4
    api_count: 2
    api_count_basis: split
    immediate_parent: salesforce
    name: Demandware
    relationship: acquisition
    score_band: developing
    score_composite: 43.7
    slug: demandware
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 2
  items:
  - &id012
    acquired: null
    agent_band: agent-aware
    agent_score: 9.9
    api_count: 1
    api_count_basis: split
    immediate_parent: salesforce
    name: Lightning Web Components
    relationship: product
    score_band: thin
    score_composite: 38.3
    slug: lightning-web-components
    source: declared
  - &id013
    acquired: null
    agent_band: agent-aware
    agent_score: 21.7
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Salesforce Commerce Cloud
    relationship: product
    score_band: thin
    score_composite: 35.0
    slug: salesforce-commerce-cloud
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 6
  items:
  - &id014
    acquired: null
    agent_band: agent-ready
    agent_score: 32.0
    api_count: 1
    api_count_basis: published
    immediate_parent: salesforce
    name: Contentful Global
    relationship: product
    score_band: emerging
    score_composite: 22.7
    slug: contentful-global
    source: prose
  - &id015
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Regrello
    relationship: acquisition
    score_band: emerging
    score_composite: 16.2
    slug: regrello
    source: declared
  - &id016
    acquired: 2024
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Own (OwnBackup)
    relationship: acquisition
    score_band: emerging
    score_composite: 16.0
    slug: own-ownbackup
    source: declared
  - &id017
    acquired: 2013
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: demandware
    name: CQuotient
    relationship: acquisition
    score_band: emerging
    score_composite: 13.4
    slug: cquotient
    source: declared
  - &id018
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Moonhub
    relationship: acquihire
    score_band: emerging
    score_composite: 12.1
    slug: moonhub
    source: prose
  - &id019
    acquired: 2024
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Zoomin
    relationship: acquisition
    score_band: emerging
    score_composite: 12.1
    slug: zoomin
    source: declared
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 13
  items:
  - &id020
    acquired: 2026
    agent_band: human-only
    agent_score: 3.4
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Cimulate
    relationship: acquisition
    score_band: minimal
    score_composite: 8.8
    slug: cimulate
    source: declared
  - &id021
    acquired: 2025
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: convergence
    relationship: acquisition
    score_band: minimal
    score_composite: 6.5
    slug: convergence
    source: declared
  - &id022
    acquired: null
    agent_band: agent-aware
    agent_score: 12.0
    api_count: 0
    api_count_basis: split
    immediate_parent: slack
    name: Screenhero
    relationship: acquisition
    score_band: minimal
    score_composite: 3.6
    slug: screenhero
    source: prose
  - &id023
    acquired: 2012
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Buddy Media
    relationship: acquisition
    score_band: minimal
    score_composite: 2.6
    slug: buddy-media
    source: declared
  - &id024
    acquired: 2013
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Exact Target
    relationship: acquisition
    score_band: minimal
    score_composite: 2.6
    slug: exact-target
    source: declared
  - &id025
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: informatica
    name: Privitar
    relationship: product
    score_band: minimal
    score_composite: 2.6
    slug: privitar
    source: parent-company-property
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
    score_composite: 2.6
    slug: spiff
    source: declared
  - &id027
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: Spindle Technologies
    relationship: acquisition
    score_band: minimal
    score_composite: 2.6
    slug: spindle-technologies
    source: declared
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
    score_composite: 2.6
    slug: steelbrick
    source: declared
  - &id029
    acquired: 2023
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: salesforce
    name: AirKit
    relationship: acquisition
    score_band: minimal
    score_composite: 2.1
    slug: airkit
    source: declared
  - &id030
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
  - &id031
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
  - &id032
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
  - &id033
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
member_on_network: 33
member_total: 33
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
- *id033
members_unrated: []
name: Salesforce
overview: 'Salesforce publishes its API surface across 33 provider profiles indexed on the APIs.io network,
  of which 33 carry a rating. The rated members span 74.4 points, from 74.4 down to 0.0.


  Its highest-rated surfaces are Slack, Salesforce Service Cloud APIs, Informatica, Salesforce Marketing
  Cloud Account Engagement (Pardot), Salesforce Experience Cloud.'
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
    score_composite: 2.6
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
    score_band: emerging
    score_composite: 13.4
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
    score_composite: 3.6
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
