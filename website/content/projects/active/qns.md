---
aliases:
    - /projects/active/qns/
    - /projects/archived/qns/
availability: live
capabilities:
    - naming
categories:
    - identity-naming-privacy
data_updated_at: "2026-12-11"
description: QNS, the QRL Name Service, gives a QRL 2.0 address a readable .qrl name. Search a name, claim it from your wallet, and set its records. A port of ENS v1 written in Hyperion, running on a QRL 2.0 test network.
display_status: Prototype · Testnet
features:
    - Search, claim and manage .qrl names in the browser at dotqrl.com
    - A name points to a QRL 2.0 address, and an address can set a primary name
    - Claims are signed in a browser extension wallet, or in a web or phone wallet paired through QRL Connect
    - 'Contracts written in Hyperion and ported from ENS v1: registry, root, reverse registrar, first-come registrar and public resolver'
    - An SDK in the repository resolves names and prepares registrations for wallets and dApps
    - Registration is free on the test network
gallery:
    - type: image
      path: qns/home.jpg
      caption: QNS home page with the .qrl name search and three steps to search, claim from your wallet, and use the name.
    - type: image
      path: qns/name-free.jpg
      caption: Search result for a free name, shown as available with free registration on the test network and the claim steps.
    - type: image
      path: qns/name-taken.jpg
      caption: Search result for a name that is already registered, shown with its owner address.
    - type: image
      path: qns/where-it-works.jpg
      caption: Where a name works, in MyQRLWallet and the ShorScan explorer, and the About section of the QNS site.
id: qns
keywords:
    - name-service
    - ens
    - hyperion
    - qrl-names
links:
    - type: website
      url: https://dotqrl.com/
    - type: application
      url: https://dotqrl.com/
      platform: web
      primary: true
    - type: social
      url: https://x.com/DigitalGuards
listed_at: "2026-12-04"
logos:
    - path: qns/icon.png
      description: QNS logo
maintainer_records:
    - name: DigitalGuards
      contact: https://github.com/DigitalGuards/myqrlwallet-qns
maintainers:
    - DigitalGuards
maturity: prototype
platforms:
    - web
primary_category: identity-naming-privacy
primary_link:
    type: application
    url: https://dotqrl.com/
    platform: web
    primary: true
primary_url: https://dotqrl.com/
project-types:
    - applications
project_type: application
publisher:
    name: DigitalGuards
    url: https://github.com/DigitalGuards/myqrlwallet-qns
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
      role: contracts
      url: https://github.com/DigitalGuards/myqrlwallet-qns
      license: GPL-3.0
secondary_categories: []
source_availability: full
title: QNS
url: /projects/qns/
---

QNS is the QRL Name Service by DigitalGuards: readable .qrl names for QRL 2.0
addresses. It is a port of ENS v1 to QRL 2.0, with contracts written in
Hyperion and adapted to 64-byte addresses.

The registration app at dotqrl.com lets a visitor search for a name, claim
it, set its records and a primary name, and look up names and addresses.
Claims are signed in the MyQRLWallet Extension, the QRL Web3 Wallet, or a web
or phone wallet paired through QRL Connect.

QNS runs on a QRL 2.0 test network today, and registration there is free.
Test names will not carry over to mainnet. The contracts have had internal
reviews only; no outside security audit has been done yet.
