---
layout: page
title: "Data by design"
description: "A fictional exercise specifying what a connected water-meter module must record (granularity, events, quality flags, backfill) so utility analytics can turn readings into decisions."
permalink: /case-studies/data-by-design/
lang: en
---

> **Illustrative exercise.** The product, figures and outcomes in this case
> study are fictional, created to demonstrate product-management method using
> public industry practice. It does not describe any employer's work.


> **At a glance** — **Problem:** a utility buys analytics, then discovers its installed modules never recorded the data those analytics need. **My role:** product manager for the module. **Key decisions:** specify data as a product contract (granularity tiers, on-device event detection, quality flags, store-and-forward backfill) inside the battery and payload budget. **Best fit for:** smart metering, product requirements, data products.

**Scenario:** The fictional "AquaTrace One" is a battery-powered, sealed
clip-on module that turns a mechanical water meter into a connected data
point. The fictional brief comes from a utility group that wants three
outcomes from the same fleet: earlier leak investigations, maintenance visits
planned before failures spread, and billing evidence solid enough to close
customer disputes. None of these outcomes is a radio feature. Each one is
decided by what the module records, how it marks that data, and what survives
a network outage.

> Analytics cannot invent data the device never captured. Every insight a
> utility wants in ten years is a requirement someone writes, or fails to
> write, today.

## Step 1: start from the decisions, not the data

The first artefact is a decision list, written with the utility's operations
teams. For each decision the team names the data it needs and the cost of
getting that data late or not at all:

- **Leak investigation.** Which accounts show continuous consumption over
  several nights, and which district areas show rising minimum night flow?
- **Maintenance planning.** Which devices report weakening batteries, repeated
  radio retries or sensor drift, grouped so one truck roll fixes a street,
  not one meter?
- **Billing confidence.** Can the utility prove what the meter measured, when
  it measured it, and whether a value was measured, estimated or recovered
  after an outage?

Working backwards from decisions stops a common failure: a data model built
around whatever was easy to transmit, reviewed years later by an analytics
team asking for fields that were never in the requirements.

## Step 2: treat granularity as a battery decision

Finer data is not free data. Every additional frame spends payload, radio
time and battery, so the fictional design uses cadence tiers instead of one
rhythm for everything:

- **Billing tier.** A daily index value, complete and provable, for every
  meter. This tier is never sacrificed.
- **Network tier.** Hourly consumption profiles for district analysis,
  activated per district or on a rotating sample rather than fleet-wide by
  default.
- **Event tier.** Bursts of finer readings around a suspected leak or anomaly,
  triggered by the device or requested by the head-end, then back to normal
  rhythm.

The product manager owns the energy arithmetic behind the tiers. A tier that
cannot survive the battery model on paper will not survive ten winters in
the ground.

## Step 3: detect at the edge, explain in the head-end

Some events lose their value if they wait for a monthly analysis. The module
detects a small, deliberate set locally: continuous flow over a defined
window, reverse flow, no flow over a long period, and device health signals
such as low battery and repeated transmission failure.

Detection is only half the requirement. Each event carries its evidence: the
threshold that fired, the readings around it, and a configurable sensitivity
set by the utility, not hard-coded by the vendor. The head-end can then
re-evaluate an event instead of trusting a bare alarm code.

Alarm volume is a product metric, not an accident. A fleet that raises
thousands of low-quality alarms trains operators to ignore all of them, so
the design budgets alarms per thousand meters and reviews the false-alarm
rate with the utility like any other quality indicator.

## Step 4: make data quality part of the data

Analytics fail quietly on data that looks complete but is not trustworthy.
The fictional data contract therefore travels with every reading:

- **Timestamp at capture**, not at arrival, with clock-drift handling defined
  in the requirements.
- **Provenance marks** distinguishing measured, estimated and backfilled
  values, so billing and analytics never treat them as equals.
- **Sequence and gap signalling**, so a missing interval is visible as a gap
  rather than silently interpolated.
- **Store-and-forward backfill** with a defined retention depth and a stated
  recovery order, so an outage produces a known backlog, not a permanent
  hole.

## Step 5: write the data contract, then version it

The module, the head-end, the billing system and the analytics tools agree on
one written contract: data points and units, resolution, event codes and
their semantics, quality flags, and what each consumer may assume. The
contract is versioned, because a fleet lives longer than any single data
model. Successor devices may record more, but the contract states what older
generations guarantee, and analytics are told which generation produced
which data.

A mixed fleet is the normal state of a water network, not an exception. A
data specification that only works for the newest device is a specification
for a fleet that does not exist.

## Trade-offs

| Tension | Fictional decision | Why |
|---|---|---|
| Granularity vs battery life | Cadence tiers, event bursts | Network insight without spending field life on routine frames |
| Edge detection vs false alarms | Small event set, evidence attached, alarm budget | Operators act on alarms they trust |
| Backfill depth vs memory and unit cost | Defined retention, stated recovery order | Outages create backlogs, not permanent holes |
| Rich data model vs open interoperability | Contract mapped to open-standard semantics | Utilities keep multi-vendor and exit options |
| Adaptive cadence vs billing predictability | Adaptive only above the guaranteed billing tier | Flexibility never eats the contractual minimum |

## Success metrics in the scenario

Share of confirmed leaks first raised by module events, false alarms per
thousand meters per month, data completeness after outages (share of gaps
recovered by backfill), time for a new utility to onboard the data feed,
battery-model variance in field trials, and the share of the fleet reporting
under the current data-contract version.

## Lessons

- Specify data from the decisions it must support, and write that list with
  the people who will act on it.
- Granularity, alarms and backfill are battery decisions wearing a data
  costume.
- A reading without provenance is a liability dressed as an asset: mark what
  was measured, estimated or recovered.
- Version the data contract like the product it is, because the fleet will
  outlive every version of it.
