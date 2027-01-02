---
api_total: 288
category: Estates
description: Broadcom is a global technology company that specializes in the design and manufacturing
  of semiconductors and other hardware components for a wide range of industries. They provide a diverse
  portfolio of products for the enterprise, data center, networking, telecommunications, and consumer
  electronics markets. Broadcom's technology is used in a variety of devices such as smartphones, tablets,
  routers, and smart TVs.
estate_rating:
  agent_avg: 9.0
  agent_band: minimal
  agent_native: 1
  agent_raw: 8.2
  agent_ready: 1
  band: emerging
  best: 61.6
  composite_avg: 17.4
  composite_band: emerging
  composite_raw: 16.7
  developing: 3
  exemplar: 0
  rating: 14.0
  scored: 31
  spread: 61.6
  strength: 7
  strong: 2
  worst: 0.0
estate_root: null
estate_root_name: null
image: https://kinlane-images.s3.amazonaws.com/shared/apis-json/icons/broadcom.png
is_subfamily: false
layout: estate
member_bands:
- band: strong
  blurb: Solid coverage with minor gaps
  count: 2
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
  - &id002
    acquired: 2023
    agent_band: agent-aware
    agent_score: 24.3
    api_count: 1
    api_count_basis: published
    immediate_parent: broadcom
    name: VMware
    relationship: acquisition
    score_band: strong
    score_composite: 56.3
    slug: vmware
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 3
  items:
  - &id003
    acquired: 2017
    agent_band: agent-aware
    agent_score: 19.2
    api_count: 1
    api_count_basis: published
    immediate_parent: broadcom
    name: Brocade
    relationship: acquisition
    score_band: developing
    score_composite: 50.9
    slug: brocade
    source: declared
  - &id004
    acquired: 2019
    agent_band: agent-aware
    agent_score: 28.0
    api_count: 1
    api_count_basis: published
    immediate_parent: broadcom
    name: Symantec
    relationship: acquisition
    score_band: developing
    score_composite: 49.2
    slug: symantec
    source: declared
  - &id005
    acquired: 2021
    agent_band: agent-aware
    agent_score: 27.5
    api_count: 3
    api_count_basis: split
    immediate_parent: broadcom
    name: AppNeta
    relationship: acquisition
    score_band: developing
    score_composite: 44.5
    slug: appneta
    source: declared
  label: Developing
  open: false
- band: thin
  blurb: Limited public surface area
  count: 4
  items:
  - &id006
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
  - &id007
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
  - &id008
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
  - &id009
    acquired: 2018
    agent_band: agent-aware
    agent_score: 12.6
    api_count: 6
    api_count_basis: split
    immediate_parent: broadcom
    name: CA Technologies (Broadcom)
    relationship: acquisition
    score_band: thin
    score_composite: 26.7
    slug: ca
    source: declared
  label: Thin
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 4
  items:
  - &id010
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
  - &id011
    acquired: 2016
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: symantec
    name: Bluecoat (Symantec)
    relationship: acquisition
    score_band: emerging
    score_composite: 21.8
    slug: bluecoat-symantec
    source: declared
  - &id012
    acquired: 2010
    agent_band: agent-aware
    agent_score: 6.3
    api_count: 1
    api_count_basis: split
    immediate_parent: ca
    name: Arcot Systems
    relationship: acquisition
    score_band: emerging
    score_composite: 21.7
    slug: arcot-systems
    source: declared
  - &id013
    acquired: null
    agent_band: human-only
    agent_score: 2.5
    api_count: 1
    api_count_basis: split
    immediate_parent: ca
    name: Runscope
    relationship: acquisition
    score_band: emerging
    score_composite: 18.1
    slug: runscope
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 18
  items:
  - &id014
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
  - &id015
    acquired: 2012
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: appneta
    name: Tracelytics
    relationship: acquisition
    score_band: minimal
    score_composite: 7.7
    slug: tracelytics
    source: declared
  - &id016
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: broadcom
    name: Avago Technologies
    relationship: rename
    score_band: minimal
    score_composite: 6.5
    slug: avago-technologies
    source: declared
  - &id017
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: broadcom
    name: MessageLabs
    relationship: acquisition
    score_band: minimal
    score_composite: 3.6
    slug: messagelabs
    source: prose
  - &id018
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: broadcom
    name: Nimsoft
    relationship: product
    score_band: minimal
    score_composite: 3.3
    slug: nimsoft
    source: parent-company-property
  - &id019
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
  - &id020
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
  - &id021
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
  - &id022
    acquired: 2004
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: symantec
    name: Brightmail
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: brightmail
    source: declared
  - &id023
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: broadcom
    name: Concord Data Systems
    relationship: product
    score_band: minimal
    score_composite: 0.0
    slug: concord-data-systems
    source: parent-company-property
  - &id024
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
  - &id025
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
  - &id026
    acquired: 2017
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: symantec
    name: Fireglass
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: fireglass
    source: declared
  - &id027
    acquired: 2013
    agent_band: human-only
    agent_score: 0.0
    api_count: 2
    api_count_basis: published
    immediate_parent: ca
    name: Flowdock (Discontinued)
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: flowdock
    source: declared
  - &id028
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
  - &id029
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: avago-technologies
    name: LSI Logic
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: lsi-logic
    source: prose
  - &id030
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
  - &id031
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: lsi
    name: Sandforce
    relationship: acquisition
    score_band: minimal
    score_composite: 0.0
    slug: sandforce
    source: prose
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 3
  items:
  - &id032
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: symantec
    name: Elastica
    relationship: product
    score_band: null
    score_composite: null
    slug: elastica
    source: parent-company-property
  - &id033
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: avago-technologies
    name: LSI
    relationship: acquisition
    score_band: null
    score_composite: null
    slug: lsi
    source: prose
  - &id034
    acquired: 2000
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: broadcom
    name: Newport Communications
    relationship: acquisition
    score_band: null
    score_composite: null
    slug: newport-communications
    source: declared
  label: Unrated
  open: false
member_on_network: 34
member_total: 34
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
- *id034
members_unrated: []
name: Broadcom
overview: 'Broadcom publishes its API surface across 34 provider profiles indexed on the APIs.io network,
  of which 34 carry a rating. The rated members span 61.6 points, from 61.6 down to 0.0.


  Its highest-rated surfaces are CloudHealth, VMware, Brocade, Symantec, AppNeta.'
parent_provider: broadcom
permalink: /estates/broadcom/
slug: broadcom
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/broadcom/apis.yml
subfamilies:
- has_page: true
  member_count: 13
  members:
  - name: CloudHealth
    score_band: strong
    score_composite: 61.6
    slug: cloudhealth
  - name: AVI Networks
    score_band: thin
    score_composite: 36.9
    slug: avi-networks
  - name: VMware Tanzu
    score_band: thin
    score_composite: 36.8
    slug: vmware-tanzu
  - name: Carbon Black
    score_band: thin
    score_composite: 33.7
    slug: carbon-black
  - name: Lastline
    score_band: emerging
    score_composite: 23.6
    slug: lastline
  - name: SpringSource
    score_band: minimal
    score_composite: 9.4
    slug: springsource
  - name: Octarine
    score_band: minimal
    score_composite: 3.2
    slug: octarine
  - name: Nicira Networks
    score_band: minimal
    score_composite: 2.8
    slug: nicira-networks
  - name: Apteligent
    score_band: minimal
    score_composite: 0.0
    slug: apteligent
  - name: Confer Technologies
    score_band: minimal
    score_composite: 0.0
    slug: confer
  - name: Datrium
    score_band: minimal
    score_composite: 0.0
    slug: datrium
  - name: Heptio
    score_band: minimal
    score_composite: 0.0
    slug: heptio
  - name: Pivotal Software
    score_band: minimal
    score_composite: 0.0
    slug: pivotal
  name: VMware
  on_network: true
  permalink: /estates/vmware/
  slug: vmware
- has_page: true
  member_count: 4
  members:
  - name: Bluecoat (Symantec)
    score_band: emerging
    score_composite: 21.8
    slug: bluecoat-symantec
  - name: Brightmail
    score_band: minimal
    score_composite: 0.0
    slug: brightmail
  - name: Fireglass
    score_band: minimal
    score_composite: 0.0
    slug: fireglass
  - name: Elastica
    score_band: null
    score_composite: null
    slug: elastica
  name: Symantec
  on_network: true
  permalink: /estates/symantec/
  slug: symantec
- has_page: true
  member_count: 3
  members:
  - name: LSI Logic
    score_band: minimal
    score_composite: 0.0
    slug: lsi-logic
  - name: Sandforce
    score_band: minimal
    score_composite: 0.0
    slug: sandforce
  - name: LSI
    score_band: null
    score_composite: null
    slug: lsi
  name: Avago Technologies
  on_network: true
  permalink: /estates/avago-technologies/
  slug: avago-technologies
- has_page: true
  member_count: 3
  members:
  - name: Arcot Systems
    score_band: emerging
    score_composite: 21.7
    slug: arcot-systems
  - name: Runscope
    score_band: emerging
    score_composite: 18.1
    slug: runscope
  - name: Flowdock (Discontinued)
    score_band: minimal
    score_composite: 0.0
    slug: flowdock
  name: CA Technologies (Broadcom)
  on_network: true
  permalink: /estates/ca/
  slug: ca
- has_page: false
  member_count: 1
  members:
  - name: Tracelytics
    score_band: minimal
    score_composite: 7.7
    slug: tracelytics
  name: AppNeta
  on_network: true
  permalink: /estates/appneta/
  slug: appneta
subfamily_page_count: 4
tags:
- Cloud Infrastructure
- Gateways
- Management
- Networks
- Observability
- Virtualization
- Fortune 500
- Broadcom
title: Broadcom
---
