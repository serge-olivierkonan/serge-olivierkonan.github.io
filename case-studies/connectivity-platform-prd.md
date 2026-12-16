---
layout: page
title: "Connectivity platform PRD"
description: "A fictional product requirements document for a device-management platform: personas, use cases, requirements, metrics, and rollout."
permalink: /case-studies/connectivity-platform-prd/
lang: en
---

> **Illustrative exercise.** The platform, company, users and figures in this
> document are fictional, created to demonstrate product-management method.
> It does not describe any employer's products or plans.

# Connectivity platform PRD

> **At a glance** — **Problem:** field devices fail silently and support has no fleet view. **My role:** platform product manager. **Key decisions:** define personas, use cases, functional and non-functional requirements, success metrics and phased rollout. **Best fit for:** IoT platforms and device management.

**Product:** "FleetLink" — a fictional device-management platform for the
AirSense sensor family from my earlier case studies, used by installers,
support teams, and portfolio managers to provision devices, monitor fleet
health, and manage firmware and configuration over the air.

> Hardware ships once; connectivity is a promise you keep every day after.
> This PRD defines the platform that keeps it.

## 1. Problem

Devices in the field fail silently: batteries fade, connectivity drops,
firmware ages, configurations drift. Without a platform view, every problem
is discovered by a customer complaint or an installer visit — the two most
expensive discovery mechanisms available. FleetLink exists to make fleet
health visible and actionable before customers notice.

## 2. Goals and non-goals

**Goals**

- Provision a new device in under five minutes, first attempt, by an installer
  with no specialist training.
- Detect silent device failure within one reporting cycle and route it to the
  right owner with context.
- Roll out firmware and configuration changes safely: staged, reversible,
  and observable.
- Give portfolio management a trustworthy view of the installed base:
  versions, health, geography, lifecycle stage.

**Non-goals**

- End-customer mobile app (separate product, separate PRD).
- Billing, subscriptions, or e-commerce.
- Replacing the CRM or ticketing system; FleetLink integrates with them.

## 3. Personas

| Persona | Job to be done | Success looks like |
|---|---|---|
| Installer | Commission devices quickly on site | Pairing succeeds first time; clear error messages when it doesn't |
| Support agent | Diagnose a device without a site visit | One screen: last contact, battery, firmware, configuration, history |
| Operations manager | Keep the fleet healthy at scale | Exceptions queue, not raw data; bulk actions with safeguards |
| Portfolio manager | Plan lifecycle and migration | Installed-base view by version, age, and health |
| Security reviewer | Trust the platform with device credentials | Least-privilege access, audit trail, credential rotation |

## 4. Key use cases

1. **Provisioning.** Installer scans a device code, assigns it to a site and
   customer, confirms first data arrives, leaves. Target: under five minutes,
   no laptop required.
2. **Silent-failure detection.** A device misses its expected reporting
   window; the platform raises an exception with last-known state and likely
   causes, assigned to support or the installer of record.
3. **Staged firmware rollout.** Release to 1% of the fleet, watch health
   metrics against a control group, expand in stages, halt automatically on
   regression thresholds, roll back if needed.
4. **Configuration change.** Push a reporting-interval change to a defined
   segment (by model, region, or customer), with preview of affected devices
   and confirmation of applied state per device.
5. **Lifecycle reporting.** Portfolio view of devices by generation, firmware,
   battery health, and support horizon — the input to end-of-life planning.

## 5. Functional requirements (extract)

- Device registry with identity, model, generation, site, customer, installer,
  and lifecycle stage; bulk import and API access.
- Provisioning flow with code scanning, duplicate detection, and guided
  error recovery.
- Health monitoring: last contact, battery trend, signal quality, error
  counters; exception rules with severity and ownership.
- Over-the-air update service: staged rollout, automatic halt criteria,
  rollback, per-device applied-state confirmation.
- Configuration management: versioned configurations, segment targeting,
  preview and audit of every change.
- Role-based access (installer, support, operations, portfolio, admin) with
  customer-level data isolation.
- Integrations: ticketing (create/update from exceptions), CRM (customer and
  site sync), data export/API for analytics.
- Full audit log: who changed what, when, on which devices.

## 6. Non-functional requirements

- **Security:** unique per-device credentials, encrypted transport, credential
  rotation and revocation, least-privilege roles, audit trail. Security
  review is a launch gate, not a follow-up.
- **Reliability:** platform availability target set with operations;
  device-facing services degrade gracefully — devices keep sensing and
  buffering when the platform is unreachable.
- **Scale:** designed for an installed base an order of magnitude above the
  fictional launch fleet, without re-architecture.
- **Privacy:** collect the minimum device and site data needed for the use
  cases above; retention periods defined per data type; customer data
  isolated and exportable/deletable on request.
- **Interoperability:** documented APIs and standard protocols preferred over
  proprietary shortcuts, so partner systems can integrate without bespoke work.

## 7. Success metrics

| Metric | Why it matters |
|---|---|
| Provisioning success rate and median time | Installer experience is the adoption gate |
| Mean time to detect silent failure | The platform's core promise |
| Firmware rollout success / rollback rate | Safety of change at scale |
| % of fleet on supported firmware | Lifecycle and security hygiene |
| Support tickets resolved without site visit | Cost and customer-experience impact |
| Exception queue age by severity | Whether operations can keep up |

Guardrail metrics: provisioning error rate by installer cohort, alert volume
per 1,000 devices (alert fatigue), and platform cost per device per month.

## 8. Rollout plan

1. **Pilot** with a small installer cohort and one device generation;
   success criteria agreed in advance (provisioning time, detection time).
2. **Expand** to all installers and generations; ticketing integration on.
3. **Harden:** staged-rollout automation, lifecycle reporting, API for
   partners.
4. **Optimise:** predictive battery/health alerts once enough history exists
   to be honest about accuracy.

Each phase has an exit review against the metrics above; scope for the next
phase is re-planned from evidence, not from the original roadmap's optimism.

## 9. Risks and open questions

- **Alert fatigue:** detection without prioritisation becomes noise.
  Mitigation: severity tiers, ownership, and a guardrail metric from day one.
- **Installer adoption:** if provisioning is slower than the old way, it will
  be bypassed. Mitigation: pilot with real installers, measure time honestly.
- **Credential lifecycle:** provisioning, rotation, revocation, and device
  transfer between customers must be designed before launch, not patched after.
- **Open:** Which connectivity bearers must be supported at launch versus
  later? What data retention do customers contractually require? Who owns
  exceptions for devices whose installer has left the network?

## 10. Reflection

A platform PRD is where hardware and software product management meet:
battery budgets, radio behaviour, and installer reality on one side;
identity, security, APIs, and data on the other. The discipline is the same
as in my hardware cases — explicit trade-offs, measurable goals, and
non-goals written down before scope writes them for you.

## Skills demonstrated

Platform product thinking · PRD craft · Persona and use-case definition ·
Metrics and guardrail design · Security and privacy requirements ·
Phased rollout planning
