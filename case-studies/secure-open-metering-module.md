---
layout: page
title: "Secure by design, open by default"
description: "A fictional exercise preparing a connected water-meter module for RED cybersecurity, Cyber Resilience Act readiness and OMS over LoRaWAN interoperability."
permalink: /case-studies/secure-open-metering-module/
lang: en
---

> **Illustrative exercise.** The product, figures and outcomes in this case
> study are fictional, created to demonstrate product-management method using
> public regulation and standards. It does not describe any employer's work.

# Secure by design, open by default

> **At a glance** — **Problem:** combine open interoperability, European product-security requirements and a long battery life in one module. **My role:** product manager for the module. **Key decisions:** treat security, interoperability and battery as one early design decision, with a readiness checklist. **Best fit for:** product security, EU compliance and smart metering.

**Scenario:** The fictional "AquaLink One" is a battery-powered, sealed clip-on
module that turns a mechanical water meter into a connected data point. It is
sold to water utilities through distributors. The fictional brief has three
requirements that pull against each other: move from proprietary mobile
reading to open fixed-network collection, meet tightening European
product-security expectations, and protect a long field life on one battery.

> Compliance is not a test at the end. For a connected module, security,
> interoperability and battery life are one product decision, made early or
> paid for late.

## Three clocks

1. **Interoperability clock.** Utilities want multi-vendor data: OMS semantics
   over LoRaWAN for fixed-network collection, with wM-Bus mobile reading as
   backup during migration and network gaps.
2. **Security clock.** RED cybersecurity requirements and Cyber Resilience Act
   readiness expect secure design, vulnerability handling, technical
   documentation and lifecycle support, not only radio performance.
3. **Battery clock.** Every extra frame, retry, alarm and configuration
   session spends the same finite energy budget that determines field life.

Naming all three clocks in the product requirements document prevents a common
failure: a module that passes radio tests, then discovers security evidence,
integration semantics or battery modelling too late.

## Step 1: map obligations to requirements

The first artefact is a traceability table, not a slide. Each public
obligation becomes a product requirement with an owner and evidence type:
radio spectrum, EMC and safety; network protection; personal-data protection;
fraud protection; vulnerability intake and disclosure process; software and
component inventory process; technical documentation; support period and
end-of-support communication.

The product manager's job is to keep this table honest. "Compliant" is not a
requirement. A requirement says what the product must do, under which
conditions, and how the team will prove it.

## Step 2: threat-model the lifecycle

A metering module has a long, physical life. The fictional threat model
follows it end to end: factory provisioning, key transfer to the utility or
its service provider, installation and activation, normal operation, alarm
handling, configuration change, ownership transfer, decommissioning and
disposal.

For each stage the team asks: what asset is at risk, who could attack it, what
is the impact on billing, privacy, network trust or field operations, and
which control is proportionate for a low-power device? This keeps security
spending focused where risk actually sits.

## Step 3: write the interoperability contract

Open standards fail in the details. The fictional interoperability contract
defines OMS data points and units, alarm semantics, clock behaviour, key
management roles, join and rejoin behaviour, mobile-backup behaviour, and
what a third-party headend must receive to bill and operate without vendor
translation layers.

Conformance testing is necessary but not sufficient. The plan also includes
multi-vendor integration tests: a different network server, a different
headend, a different mobile-reading tool. Interoperability is proven at the
seams, not inside one supplier's lab.

## Step 4: protect the battery budget

Data richness is a product choice with an energy price. The fictional design
uses cadence tiers: routine consumption data at a sustainable rhythm,
prioritised alarms when field conditions matter, and strict retry limits so a
coverage problem cannot silently consume years of battery.

The battery model is treated as a living forecast. Field trials measure frame
counts, retry rates, temperature exposure and alarm frequency against the
model, and the product manager owns the variance discussion before launch
claims are written.

## Step 5: design the evidence

Evidence is planned before testing starts: requirements traceability, test
reports, component and software inventory process, vulnerability triage
records, customer security documentation, installation guidance and
end-of-support wording. If evidence is assembled afterwards, gaps become
schedule risk.

## Trade-offs

| Tension | Fictional decision | Why |
|---|---|---|
| Proprietary protocol vs open standards | Open-standard first, hybrid AMR/AMI | Utilities buy ecosystems and exit options, not only devices |
| Frequent data vs battery life | Cadence tiers plus prioritised alarms | Billing and leak value without spending field life on routine frames |
| Security capability vs unit cost | Security in the PRD, proportionate controls | Retrofitting trust is more expensive than designing it |
| One global design vs regional variants | Common core, variants only where spectrum or approval forces them | Complexity is a lifecycle cost, not only a launch cost |
| Certification scope vs launch timing | Evidence plan before test booking | Late evidence moves dates more than late engineering |

## Success metrics in the scenario

Conformance and integration pass rate, time to integrate a new utility
headend, alarm latency, battery-model variance in field trials, vulnerability
triage time, documentation completeness, and the share of meters still
readable by mobile backup during fixed-network outages.

## Public regulation timeline

Generic public milestones only, not a product status claim: RED cybersecurity
requirements apply from 1 August 2025; Cyber Resilience Act vulnerability and
incident reporting applies from 11 September 2026; main CRA obligations apply
from 11 December 2027.

[Download the readiness checklist]({{ "/assets/downloads/security-interoperability-readiness-checklist.md" | relative_url }})

## Lessons

- Security, interoperability and battery life belong in the same requirements
  conversation.
- An open standard is a contract; test the seams with other vendors.
- Evidence designed early is schedule protection.
- Hybrid AMR/AMI is a migration strategy, not a trade-off: it lets utilities
  move at their pace without replacing installed meters.
