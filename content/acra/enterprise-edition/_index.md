---
title: Enterprise edition
weight: 12
---

# Acra Enterprise Edition

{{< hint info >}}
We are merging Acra Community Edition and Acra Enterprise Edition documentation here, so some sections are updating in realtime :)
{{< /hint>}}

[Acra Community Edition](https://github.com/cossacklabs/acra) has been built to satisfy the needs of security community, startups and technology/security enthusiasts. Acra Community Edition exposes source code of all the security controls and cryptosystems for public review, testing and usage. 

Enterprise environments often have additional requirements related to security, infrastructure, integration and operations that go beyond the standard capabilities of Acra Community Edition.

Acra Enterprise Edition is a bespoke data security solution built on Acra, tailored to address these requirements through extended functionality, custom integrations and engineering adapted to each organisation’s infrastructure and use cases.

**Would you like to evaluate Acra Enterprise Edition? Drop us a line at [sales@cossacklabs.com](mailto:sales@cossacklabs.com).**

## Why Acra Enterprise Edition?

Acra Enterprise Edition is tailored for enterprise businesses with multiple apps or databases. It's faster, easier to maintain and automate, and is boosted by our years of experience doing data security.

Acra Enterprise Edition is compatible with Acra Community Edition (you can start with Acra Community Edition and migrate to Acra Enterprise Edition later).

### Key management

  * Additional key management options - different ways to trigger key rotation / revocation / generation that are more characteristic of large-scale commercial use-cases. 
  * Custom key schedules - being able to override some key management automation attributes.
  * Customizable key stores - Acra can store intermediary keys in a number of formats. Acra Enterprise Edition provides even more flexibility when doing so.
  * Hardened key lifecycle - we are researching different ways to improve Acra's resilience in hostile environment, including schemes which do not require master key to ever leave HSM/KMS, etc.
  * Custom crypto-primitives – Acra can be built with FIPS-compliant source of crypto-primitives, GOST-compliant, with BoringSSL, LibreSSL or HSM support.
  * More KMS are supported. 

See [Key management guides](/acra/security-controls/key-management/).


### Policy / configuration management

  * Every Acra configuration, in essence, is a security policy that combines a number of powerful Acra's controls on one enforcement point (like AcraServer or AcraTranslator).
  * Acra Enterprise Edition features advanced configuration engine that allows you to create more expressive security policies, apply better-differentiated configurations to different connections / users on the same Acra node. 

See [Policy management guides](/acra/configuring-maintaining/policies-enterprise/).


### Security automation

  * Acra Community Edition out of the box allows you to automate security reactions, use security events to trigger certain behaviours inside Acra or outside. 
  * Acra Enterprise Edition extends that capability with more signals, more internal reaction types and easier integration with SIEM/SOAR systems. 


See [Security automation guides](/acra/security-controls/security-logging-and-events/programmatic-reactions/).


### Even more convenient infrastructure

  * Acra Enterprise Edition separates control plane (configuration management) from data plane (point of enforcing security policy).
  * Acra Enterprise Edition allows spawning enforcement nodes (SQL Proxies and APIs) easily and manage their load.
  * Acra Enterprise Edition allows more flexible distribution of key storage / management components.




## How to evaluate and get started

### 1. Start with Acra Community Edition and examples.

Check [Acra Community Edition](https://github.com/cossacklabs/acra) on GitHub. Play with [Acra engineering examples](https://github.com/cossacklabs/acra-engineering-demo) – a collection of ready-to-try projects with Acra, database, web application and monitoring tools. Learn how easy it is to integrate Acra data protection into existing application.


### 2. Paid pilot / PoC, highly customized for your use case.

Sign NDA, Acra Evaluation license and consulting agreement.

We allocate engineering time to build your exact architecture and use cases, advise you on optimal configurations, tune data model and queries.

After evaluating PoC, your team is confident that you can attain your security objectives with Acra prior to buy-in. 

Would you like to evaluate Acra Enterprise Edition? Drop us a line at [sales@cossacklabs.com](mailto:sales@cossacklabs.com).

