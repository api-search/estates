---
api_total: 18
category: Estates
description: APIs and developer resources from Red Hat, a leading provider of enterprise open source solutions
  including Linux, cloud, container, and Kubernetes technologies. Red Hat delivers hybrid cloud solutions,
  open source platforms, and enterprise support, enabling organizations to build, deploy, and manage applications
  across on‑premises, public cloud, and edge environments with a focus on security, automation, and scalability.
estate_rating:
  agent_avg: 15.6
  agent_band: emerging
  agent_native: 0
  agent_raw: 18.2
  agent_ready: 2
  band: emerging
  best: 66.6
  composite_avg: 29.3
  composite_band: thin
  composite_raw: 35.7
  developing: 2
  exemplar: 1
  rating: 23.8
  scored: 7
  spread: 64.0
  strength: 7
  strong: 1
  worst: 2.6
estate_root: ibm
estate_root_name: IBM
image: https://www.redhat.com/cms/managed-files/Logo-Red_Hat-A-Standard-RGB.svg
is_subfamily: true
layout: estate
member_bands:
- band: exemplar
  blurb: Complete, well-documented, and agent-ready
  count: 1
  items:
  - &id001
    acquired: null
    agent_band: agent-ready
    agent_score: 37.7
    api_count: 5
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat Ansible Automation Platform
    relationship: product
    score_band: exemplar
    score_composite: 66.6
    slug: red-hat-ansible-automation-platform
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 1
  items:
  - &id002
    acquired: null
    agent_band: agent-aware
    agent_score: 19.0
    api_count: 2
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat OpenShift
    relationship: product
    score_band: strong
    score_composite: 55.7
    slug: red-hat-openshift
    source: declared
  label: Strong
  open: true
- band: developing
  blurb: Usable, with meaningful gaps to close
  count: 2
  items:
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 24.4
    api_count: 5
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat 3scale
    relationship: product
    score_band: developing
    score_composite: 50.7
    slug: red-hat-3scale
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 30.4
    api_count: 1
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat Enterprise Linux 8
    relationship: product
    score_band: developing
    score_composite: 45.6
    slug: red-hat-enterprise-linux-8
    source: declared
  label: Developing
  open: false
- band: emerging
  blurb: Early or largely undocumented
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 16.1
    api_count: 5
    api_count_basis: split
    immediate_parent: red-hat
    name: JBoss
    relationship: subsidiary
    score_band: emerging
    score_composite: 26.0
    slug: jboss
    source: prose
  label: Emerging
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 2
  items:
  - &id006
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: red-hat-openshift
    name: CoreOS
    relationship: product
    score_band: minimal
    score_composite: 2.9
    slug: coreos
    source: prose
  - &id007
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 0
    api_count_basis: split
    immediate_parent: red-hat
    name: Qumranet
    relationship: acquisition
    score_band: minimal
    score_composite: 2.6
    slug: qumranet
    source: prose
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id008
    acquired: null
    agent_band: null
    agent_score: null
    api_count: 0
    api_count_basis: split
    immediate_parent: red-hat
    name: NeuralMagic
    relationship: acquisition
    score_band: null
    score_composite: null
    slug: neuralmagic
    source: prose
  label: Unrated
  open: false
member_on_network: 8
member_total: 8
members:
- *id001
- *id002
- *id003
- *id004
- *id005
- *id006
- *id007
- *id008
members_unrated: []
name: Red Hat
overview: 'Red Hat publishes its API surface across 8 provider profiles indexed on the APIs.io network,
  of which 8 carry a rating. The rated members span 64.0 points, from 66.6 down to 2.6.


  Its highest-rated surfaces are Red Hat Ansible Automation Platform, Red Hat OpenShift, Red Hat 3scale,
  Red Hat Enterprise Linux 8, JBoss.'
parent_provider: red-hat
permalink: /estates/red-hat/
slug: red-hat
source_filename: apis.yml
source_heading: Source (apis.yml)
source_yaml_url: https://artifacts.apis.io/red-hat/apis.yml
subfamilies:
- has_page: false
  member_count: 1
  members:
  - name: CoreOS
    score_band: minimal
    score_composite: 2.9
    slug: coreos
  name: Red Hat OpenShift
  on_network: true
  permalink: /estates/red-hat-openshift/
  slug: red-hat-openshift
tags:
- Red Hat
- Cloud
- Containers
- Enterprise
- Hybrid Cloud
- Kubernetes
- Linux
- Open Source
title: Red Hat
---
