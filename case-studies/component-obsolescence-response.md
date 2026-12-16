---
layout: page
title: "When a critical component dies"
description: "A fictional simulation of responding to component obsolescence in a connected device: options analysis, business-case structure, and risk management."
permalink: /case-studies/component-obsolescence-response/
lang: en
---

> **Illustrative exercise.** The product, supplier, figures and outcomes in
> this case study are fictional, created to demonstrate product-management
> method. It does not describe any employer's work.

# When a critical component dies

> **At a glance** — **Problem:** a single-source critical component is discontinued and stock runs out in months. **My role:** product manager leading the response. **Key decisions:** compare last-time buy, redesign and requalification, and build a bridge plan. **Best fit for:** lifecycle management, supply risk and portfolio continuity.

**Scenario:** The fictional "AirSense Two" sensor from my earlier case studies
depends on a single-source air-quality sensing element. The fictional supplier
announces end-of-life: last orders in 90 days, final delivery six months
later. Current stock plus confirmed orders cover about five months of the
invented demand of 8,000 units per month. A replacement sensor exists, but it
needs board changes, firmware calibration work, and requalification.

> Component obsolescence can kill a healthy product line. The product
> manager's job is to turn an emergency into a decision — with options,
> numbers, and a bridge plan — before the stock runs out.

## First move: size the clock

Before debating solutions, establish three facts:

1. **Coverage:** stock and confirmed orders ÷ monthly demand = months of
   runway (here, about five).
2. **Lead times:** last-order deadline, final delivery, redesign duration,
   qualification duration, certification impact.
3. **Exposure:** revenue and margin at risk per month of stock-out, plus
   contractual or channel commitments that cannot slip.

In this scenario the maths is unforgiving: a redesign-plus-qualification path
estimated at seven months cannot land inside a five-month runway. So whatever
the long-term answer, a **bridge** is required. Naming that gap early is what
separates a managed transition from a crisis.

## Options analysis

| Option | What it means | Cost shape (invented) | Main risk |
|---|---|---|---|
| A. Last-time buy only | Buy enough old sensors to cover the product's remaining life | Large one-off inventory; storage and write-off risk | Demand forecast error; cash tied up; still single-source |
| B. Redesign to replacement sensor | Board + firmware + requalification | One-off engineering and qualification cost; possible unit-cost change | Schedule slip; performance differences customers can notice |
| C. Dual-source redesign | Qualify two replacement sensors from different suppliers | Highest one-off cost; two qualification paths | Complexity; split volumes weaken pricing |
| D. Accelerate next generation | Pull the successor product forward and retire this one early | Highest disruption; channel migration under time pressure | Successor not ready; repeats the problem at larger scale |
| E. Bridge + redesign (A-lite + B) | Modest last-time buy to cover the redesign window, then switch | Balanced: limited inventory, one engineering programme | Requires disciplined execution on both tracks |

## Recommendation in the scenario: E, with C as the design goal

Buy bridge stock for roughly three extra months — enough to cover the
redesign window with contingency, not enough to become a warehouse problem —
and redesign to the replacement sensor, laying out the board so a second
source can be qualified later without another redesign. Option D is rejected:
accelerating a successor under duress trades a component problem for a
product problem. Option A alone is rejected because it converts a supply risk
into an inventory bet on a demand forecast.

## Business-case structure

A leadership-ready case fits on a few pages if it answers, in order:

1. **Problem and clock** — what ends, when, and what stock-out would cost per
   month (invented figures, clearly labelled in the exercise).
2. **Options compared** — one-off cost, unit-cost impact, schedule, risk,
   and effect on customers for each option in the table above.
3. **Recommendation and bridge plan** — quantities, dates relative to the
   last-order deadline, and decision gates.
4. **Risks and mitigations** — the register below.
5. **What we need decided, by when** — because the last-order deadline makes
   "decide later" a decision by default.

## Risk register (extract)

| Risk | Mitigation |
|---|---|
| Replacement sensor performance differs (accuracy, drift, warm-up) | Early bench comparison against the old part; calibration plan in firmware; customer-facing spec review before commitment |
| Qualification or certification slips | Bridge stock sized with contingency; parallel test paths; weekly gate reviews |
| Demand spikes during the bridge window | Allocation rules agreed with Sales in advance; last-time-buy quantity reviewed at the order deadline, not before |
| Supplier's final delivery is short or late | Confirm allocation in writing; split deliveries; safety stock held separately from production stock |
| Channels panic-buy or lose confidence | Proactive communication: continuity plan first, dates second, no surprises |

## Execution rhythm

Weekly cross-functional review (engineering, supply chain, operations, sales,
support) against three numbers: bridge-stock coverage in weeks, redesign
milestone status, and forecast demand. Escalate on variance, not on
schedule. Customer communication follows the same rule as end-of-life:
continuity plan first, so the market hears a solution before it hears a
problem.

## Prevention: the real deliverable

The cheapest obsolescence response is the one designed in advance:

- **Dual-source critical components** at design time, or at least design for
  a second source (footprint, firmware abstraction).
- **Lifecycle monitoring** of the bill of materials: supplier status reviews
  on a fixed cadence, with years-of-supply checks for single-source parts.
- **Abstraction layers** in firmware so a sensor swap is a calibration task,
  not a rewrite.
- **Contractual notice periods** negotiated before you need them.

## Reflection

Obsolescence is not bad luck; it is a scheduled event you either see coming
or you don't. The product manager's contribution is rarely technical — it is
sizing the clock honestly, forcing options onto one page, and getting a
decision made while options still exist.

## Skills demonstrated

Risk management · Options and business-case analysis · Supply-chain
collaboration · Schedule and bridge planning · Stakeholder communication ·
Design-for-lifecycle thinking
