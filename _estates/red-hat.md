---
api_total: 49
category: Estates
description: APIs and developer resources from Red Hat, a leading provider of enterprise open source solutions
  including Linux, cloud, container, and Kubernetes technologies. Red Hat delivers hybrid cloud solutions,
  open source platforms, and enterprise support, enabling organizations to build, deploy, and manage applications
  across on‑premises, public cloud, and edge environments with a focus on security, automation, and scalability.
estate_rating:
  agent_avg: 17.0
  agent_band: emerging
  agent_native: 0
  agent_raw: 19.0
  agent_ready: 3
  band: thin
  best: 69.1
  composite_avg: 31.0
  composite_band: thin
  composite_raw: 37.0
  developing: 0
  exemplar: 1
  rating: 25.4
  scored: 8
  spread: 66.7
  strength: 9
  strong: 3
  worst: 2.4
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
    agent_score: 39.6
    api_count: 5
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat Ansible Automation Platform
    relationship: product
    score_band: exemplar
    score_composite: 69.1
    slug: red-hat-ansible-automation-platform
    source: declared
  label: Exemplar
  open: true
- band: strong
  blurb: Solid coverage with minor gaps
  count: 3
  items:
  - &id002
    acquired: null
    agent_band: agent-ready
    agent_score: 30.9
    api_count: 11
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat OpenShift
    relationship: product
    score_band: strong
    score_composite: 65.5
    slug: red-hat-openshift
    source: declared
  - &id003
    acquired: null
    agent_band: agent-aware
    agent_score: 26.8
    api_count: 19
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat 3scale
    relationship: product
    score_band: strong
    score_composite: 62.2
    slug: red-hat-3scale
    source: declared
  - &id004
    acquired: null
    agent_band: agent-ready
    agent_score: 32.2
    api_count: 7
    api_count_basis: published
    immediate_parent: red-hat
    name: Red Hat Enterprise Linux 8
    relationship: product
    score_band: strong
    score_composite: 57.7
    slug: red-hat-enterprise-linux-8
    source: declared
  label: Strong
  open: true
- band: thin
  blurb: Limited public surface area
  count: 1
  items:
  - &id005
    acquired: null
    agent_band: agent-aware
    agent_score: 20.3
    api_count: 6
    api_count_basis: split
    immediate_parent: red-hat
    name: JBoss
    relationship: subsidiary
    score_band: thin
    score_composite: 31.5
    slug: jboss
    source: prose
  label: Thin
  open: false
- band: minimal
  blurb: Almost no public developer surface
  count: 3
  items:
  - &id006
    acquired: null
    agent_band: human-only
    agent_score: 1.9
    api_count: 0
    api_count_basis: split
    immediate_parent: red-hat-openshift
    name: CoreOS
    relationship: product
    score_band: minimal
    score_composite: 4.9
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
    score_composite: 2.7
    slug: qumranet
    source: prose
  - &id008
    acquired: null
    agent_band: human-only
    agent_score: 0.0
    api_count: 1
    api_count_basis: split
    immediate_parent: red-hat
    name: Neural Magic
    relationship: acquisition
    score_band: minimal
    score_composite: 2.4
    slug: neural-magic
    source: prose
  label: Minimal
  open: false
- band: unrated
  blurb: Not yet scored
  count: 1
  items:
  - &id009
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
member_on_network: 9
member_total: 9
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
members_unrated: []
name: Red Hat
overview: 'Red Hat publishes its API surface across 9 provider profiles indexed on the APIs.io network,
  of which 9 carry a rating. The rated members span 66.7 points, from 69.1 down to 2.4.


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
    score_composite: 4.9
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
