---
layout: page
title: Case studies
permalink: /case-studies/
---

My project work is under confidentiality, so these case studies demonstrate method through
**fictional exercises with invented data** and **public sources with
citations**. They never describe, rename, or disguise real projects.

## Published

<div class="case-filters" role="group" aria-label="Filter case studies by skill">
<button type="button" class="case-filter is-active" data-filter="all">All</button>
<button type="button" class="case-filter" data-filter="pricing">Pricing</button>
<button type="button" class="case-filter" data-filter="lifecycle">Lifecycle</button>
<button type="button" class="case-filter" data-filter="platform">Platform / PRD</button>
<button type="button" class="case-filter" data-filter="security">Security &amp; compliance</button>
<button type="button" class="case-filter" data-filter="competitive">Competitive analysis</button>
</div>

<div class="case-card" data-tags="platform" markdown="1">

### [Connectivity platform PRD]({{ "/case-studies/connectivity-platform-prd/" | relative_url }})
*Illustrative exercise · ~6 min read · PRD · Platform · Requirements · Metrics*

A fictional device-management platform defined end to
end: personas, use cases, functional and non-functional requirements, success
metrics, phased rollout, risks and open questions.

</div>

<div class="case-card" data-tags="pricing" markdown="1">

### [Pricing a connected device without killing the channel]({{ "/case-studies/product-pricing-connected-hardware/" | relative_url }})
*Illustrative exercise · ~4 min read · Pricing · Tier pricing · Margin · Channel*

A fictional hardware pricing exercise: cost build-up,
volume, channel and feature tiers, competitor ceiling, stress tests and
discount guardrails.

</div>

<div class="case-card" data-tags="security platform" markdown="1">

### [Secure by design, open by default]({{ "/case-studies/secure-open-metering-module/" | relative_url }})
*Illustrative exercise · ~5 min read · RED Cyber · CRA · OMS/LoRaWAN · Interoperability*

A fictional water-meter module prepared for European
product-security requirements and open fixed-network collection, without
spending its battery budget.

</div>

<div class="case-card" data-tags="platform" markdown="1">

### [Data by design]({{ "/case-studies/data-by-design/" | relative_url }})
*Illustrative exercise · ~5 min read · Data quality · Events · Analytics · Requirements*

Specifying what a fictional meter module must record (granularity
tiers, on-device events, quality flags, backfill) so a utility's analytics
can turn readings into leak investigations and maintenance decisions.

</div>

<div class="case-card" data-tags="competitive pricing" markdown="1">

### [Product teardown: three air purifiers, three strategies]({{ "/case-studies/public-teardown-air-purifiers/" | relative_url }})
*Public-source exercise · ~5 min read · Teardown · Pricing · Competitive analysis*

IKEA, Xiaomi, and Levoit compared on published
specifications only — CADR normalisation, filter economics, connectivity,
and the decisions the analysis would inform.

</div>

<div class="case-card" data-tags="pricing lifecycle" markdown="1">

### [Launching a connected home device]({{ "/case-studies/connected-device-launch/" | relative_url }})
*Illustrative exercise · ~3 min read · Launch · Battery trade-offs · Pricing*

Requirements, battery-life trade-offs, pricing logic,
and launch sequencing for a fictional battery-powered sensor.

</div>

<div class="case-card" data-tags="lifecycle" markdown="1">

### [End-of-life migration playbook]({{ "/case-studies/end-of-life-migration-playbook/" | relative_url }})
*Illustrative exercise · ~5 min read · End-of-life · Migration · Inventory*

Retiring a fictional first-generation device while its
successor ramps: phase-in/phase-out planning, inventory exposure, customer
communication — plus a downloadable migration checklist.

</div>

<div class="case-card" data-tags="lifecycle" markdown="1">

### [When a critical component dies]({{ "/case-studies/component-obsolescence-response/" | relative_url }})
*Illustrative exercise · ~5 min read · Obsolescence · Business case · Risk*

A fictional single-source sensor is discontinued:
sizing the clock, comparing five response options, structuring the business
case, and designing obsolescence out of the next product.

</div>

<script>
document.querySelectorAll('.case-filter').forEach(function (b) {
  b.addEventListener('click', function () {
    document.querySelectorAll('.case-filter').forEach(function (x) { x.classList.remove('is-active'); });
    b.classList.add('is-active');
    var f = b.getAttribute('data-filter');
    document.querySelectorAll('.case-card').forEach(function (c) {
      c.style.display = (f === 'all' || (c.getAttribute('data-tags') || '').split(' ').indexOf(f) !== -1) ? '' : 'none';
    });
  });
});
</script>
