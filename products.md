---
layout: page
title: Products
permalink: /products/
lang: en
---

In my current role I manage a portfolio of residential smart-water
communication modules: battery-powered radio devices that turn mechanical
water meters into connected data points for utilities. The products below
are public; descriptions are drawn from the manufacturer's published
datasheets, linked under each product.

## Cyble VE4-ITR / Cyble SM4

<div class="product-gallery">
  <button class="gallery-btn prev" type="button" aria-label="Previous photo">‹</button>
  <div class="gallery-track">
    <img src="{{ "/assets/images/cyble-sm4.jpg" | relative_url }}" alt="Cyble VE4-ITR / Cyble SM4 module">
    <img src="{{ "/assets/images/cyble-sm4-meter.jpg" | relative_url }}" alt="Cyble VE4-ITR / Cyble SM4 module mounted on a water meter">
  </div>
  <button class="gallery-btn next" type="button" aria-label="Next photo">›</button>
</div>

The current-generation communication module in the portfolio, succeeding
the Cyble G3. I participated in its product development lifecycle from
validation through launch and go-to-market, working across R&D,
manufacturing, supply chain, sales and support. It is a high-volume
residential product, where unit cost, battery life and manufacturability
decisions are made at production scale. Its radio-agile design supports
mobile reading and fixed-network collection, with local NFC configuration,
sealed IP68 construction and a long-life battery design for harsh meter
environments.

[Official product page and datasheet](https://es.itron.com/en/products/cyble-sm4)

## Cyble G3-ITR / Cyble 4IoT

<div class="product-gallery">
  <button class="gallery-btn prev" type="button" aria-label="Previous photo">‹</button>
  <div class="gallery-track">
    <img src="{{ "/assets/images/cyble-g3-itr.jpg" | relative_url }}" alt="Cyble G3-ITR radio transmitter">
    <img src="{{ "/assets/images/cyble-g3-aquadis.jpg" | relative_url }}" alt="Cyble G3-ITR on an Aquadis+ water meter">
    <img src="{{ "/assets/images/cyble-g3-black.jpg" | relative_url }}" alt="Cyble G3-ITR on a black water meter">
  </div>
  <button class="gallery-btn next" type="button" aria-label="Next photo">›</button>
</div>

A compact radio transmitter for water meters, supporting drive-by reading
and IoT data collection. I managed this established product through its
end-of-life transition: phase-out planning, successor introduction, and
continuity for the installed base.

[Official product page and datasheet](https://emea.itron.com/de/products/cyble-g3-itr)

## Cyble LRFv2

<div class="product-gallery">
  <button class="gallery-btn prev" type="button" aria-label="Previous photo">‹</button>
  <div class="gallery-track">
    <img src="{{ "/assets/images/cyble-lrfv2.jpg" | relative_url }}" alt="Cyble LRFv2 communication module">
    <img src="{{ "/assets/images/cyble-lrfv2-meter.jpg" | relative_url }}" alt="Cyble LRFv2 module mounted on a water meter">
  </div>
  <button class="gallery-btn next" type="button" aria-label="Next photo">›</button>
</div>

A communication module compatible with the manufacturer's range of cold
and hot water meters pre-equipped with a Cyble target. I manage its
lifecycle, including long-term continuity planning for a large installed
base with long field lifetimes. It supports long-range fixed-network
collection and intelligent metering functions such as alarms, flow
supervision and load-profile data, with secured communication and sealed
IP68 construction for flooded environments.

[Official product page and datasheet](https://emea.itron.com/zh/products/cyble-lrfv2)

The work behind these products, pricing, lifecycle, interoperability and
security, transfers across connected devices. The case studies show that
method applied beyond metering.

---

*Product names, descriptions and images are public information from the
manufacturer's website and published datasheets. Product images © Itron.*

*No internal figures, plans or customer details are shared here; I am happy to discuss my experience and approach in conversation.*

## Selected work

- **New-generation module launch** — Gathering market requirements and aligning
  R&D, manufacturing, supply chain, sales and support on the trade-offs that
  define a connected device: battery life, connectivity, data cadence and unit
  cost; preparing product letters, installation guides and launch materials.
- **End-of-life transition** — Managed the phase-out of a legacy module and
  phase-in of its successor, controlling excess and obsolescence while keeping
  customers supplied and informed.
- **Component obsolescence** — Building business cases and cross-functional
  roadmaps to replace modules facing critical component end-of-life, securing
  delivery continuity.
- **Secure device lifecycle** — Secure device identity and key management
  as part of product security and interoperability work for multi-vendor
  metering infrastructure.
- **Interoperability and open standards** — Driving LoRaWAN and OMSv4
  interoperability initiatives for connected metering, aligning radio,
  data-model, security and key-management requirements for integration into
  multi-vendor fixed-network and walk-by/drive-by ecosystems.
- **Product security and EU regulatory compliance** — Leading cross-functional
  readiness for RED cybersecurity and Cyber Resilience Act requirements across
  connected communication modules, aligning product security, technical
  documentation, vulnerability management and lifecycle support with
  engineering, quality, regulatory and support teams.
- **Regional compliance and market access** — Coordinating product requirements
  across European and Asia-Pacific regulatory frameworks, covering radio
  spectrum, EMC, product safety, cybersecurity, substances, batteries and
  end-of-life obligations.
- **IoT device decommissioning and recycling** — Planning secure retirement of connected devices: data/key removal, battery handling, materials recovery, WEEE/recycling routes and customer communication, so end of life protects users, partners and the environment.
- **AMI/AMR migration** — Coordinating migration paths between walk-by/drive-by
  reading and fixed-network collection, balancing coverage, data cadence,
  battery life, installed-base continuity and utility operating models.
- **Data and alarm use cases** — Defining metering data and alarm requirements
  beyond billing, including consumption profiles, flow supervision, backflow,
  leak and tamper events, so utilities can act on field conditions earlier.
- **Non-revenue water and hybrid AMR/AMI** — Translating utility use cases into module requirements: leak, backflow, tamper and abnormal-consumption alarms, data granularity balanced against battery life, and AMR backup alongside fixed-network AMI so migration does not strand the installed base.
- **Forecasting, quality and sustaining** — Aligning demand forecasts, supply
  continuity, inventory exposure, field-quality feedback and sustaining
  actions across manufacturing, supply chain, quality, sales and support.
- **Pricing and portfolio management** — Commercial decision-making for a
  connected-device portfolio, managing the portfolio day to day with sales,
  R&D and validation teams.
- **Competitive analysis** — Continuously assessing competing offerings on
  customer value, total cost of ownership and market positioning; using the
  findings to refine product positioning and go-to-market priorities.

<script>
  document.querySelectorAll('.product-gallery').forEach(function (g) {
    var track = g.querySelector('.gallery-track');
    var imgs = track.querySelectorAll('img');
    var idx = 0, timer = null;
    function setH() { track.style.height = imgs[idx].clientHeight + 'px'; }
    function go(i) {
      idx = Math.max(0, Math.min(i, imgs.length - 1));
      track.scrollTo({ left: imgs[idx].offsetLeft - track.offsetLeft, behavior: 'smooth' });
      setH();
    }
    g.querySelector('.prev').addEventListener('click', function () { go(idx - 1); });
    g.querySelector('.next').addEventListener('click', function () { go(idx + 1); });
    imgs.forEach(function (im) { im.addEventListener('load', setH); });
    window.addEventListener('resize', setH);
    window.addEventListener('load', setH);
    setH();
    track.addEventListener('scroll', function () {
      clearTimeout(timer);
      timer = setTimeout(function () {
        var best = 0, bestDist = Infinity;
        imgs.forEach(function (im, i) {
          var d = Math.abs((im.offsetLeft - track.offsetLeft) - track.scrollLeft);
          if (d < bestDist) { bestDist = d; best = i; }
        });
        idx = best;
        setH();
      }, 120);
    });
  });
</script>
