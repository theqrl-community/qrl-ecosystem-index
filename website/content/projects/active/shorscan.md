---
aliases:
    - /projects/active/shorscan/
    - /projects/archived/shorscan/
    - /projects/zondscan/
    - /projects/active/zondscan/
    - /projects/archived/zondscan/
availability: live
capabilities:
    - explorer
    - analytics
    - faucet
categories:
    - network-operations
data_updated_at: "2026-12-11"
description: A QRL 2.0 block explorer for browsing blocks, transactions, smart contracts, validators, addresses, and chain activity.
display_status: Beta · Testnet
features:
    - Real-time QRL 2.0 blockchain data exploration
    - Transaction, block, smart contract, and validator views
    - Address details, balance checking, richlist, gas tracker, and unit conversion tools
    - Staking calculator, test network faucet, and a Learn section with plain-English guides
    - Public REST API with an OpenAPI 3.1 specification
    - Next.js frontend with a Go-powered backend API
    - Responsive web interface for desktop and mobile devices
gallery:
    - type: image
      path: shorscan/network-overview.jpg
      caption: Home page with chain statistics, search, latest blocks, and latest transactions on the QRL 2.0 testnet.
    - type: image
      path: shorscan/transactions.jpg
      caption: Transaction list with type, sender, recipient, block, and amount in Quanta.
    - type: image
      path: shorscan/validators.jpg
      caption: Validator dashboard with epoch progress, validator counts, total stake, and sync committee participation.
    - type: image
      path: shorscan/learn.jpg
      caption: Learn section with plain-English guides to QRL 2.0, units, staking, and the explorer.
id: shorscan
keywords:
    - explorer
    - validators
links:
    - type: website
      url: https://shorscan.com/
      primary: true
listed_at: "2026-06-09"
logos:
    - path: shorscan/icon.png
      description: ShorScan logo
maintainer_records:
    - name: DigitalGuards
      contact: https://github.com/DigitalGuards/shorscan
maintainers:
    - DigitalGuards
maturity: beta
platforms:
    - web
previous_names:
    - ZondScan
primary_category: network-operations
primary_link:
    type: website
    url: https://shorscan.com/
    primary: true
primary_url: https://shorscan.com/
project-types:
    - applications
project_type: application
publisher:
    name: DigitalGuards
    url: https://github.com/DigitalGuards/shorscan
publishers:
    - DigitalGuards
qrl_environments:
    - testnet
qrl_generations:
    - "2.0"
qrl_relationship: native
qrl_support:
    - generation: "2.0"
      environments:
        - testnet
repositories:
    - id: main
      role: client
      url: https://github.com/DigitalGuards/shorscan
      license: MIT
secondary_categories: []
source_availability: full
title: ShorScan
url: /projects/shorscan/
---

ShorScan is the DigitalGuards block explorer for QRL 2.0. It was called
ZondScan before, and zondscan.com forwards to shorscan.com. It provides a
web interface for exploring blocks, transactions, smart contracts,
validators, addresses, and network activity.

The project is open source and built with a Next.js frontend, a Go backend
API, and a blockchain synchronizer that indexes QRL 2.0 data into MongoDB
for fast lookup and analysis.
