---
layout: page
title: Études de cas
permalink: /fr/case-studies/
lang: fr
description: "Études de cas illustratives et analyses fondées sur des sources publiques : tarification, sécurité des produits, interopérabilité et fin de vie d'équipements connectés."
---

Mon travail de projet est couvert par un accord de confidentialité : ces
études de cas démontrent donc ma méthode à travers des **exercices fictifs
avec des données inventées** et des **sources publiques citées**. Elles ne
décrivent, ne renomment ni ne déguisent jamais de projets réels.

## Publiées

<div class="case-filters" role="group" aria-label="Filtrer les études de cas par compétence">
<button type="button" class="case-filter is-active" data-filter="all">Toutes</button>
<button type="button" class="case-filter" data-filter="pricing">Tarification</button>
<button type="button" class="case-filter" data-filter="lifecycle">Cycle de vie</button>
<button type="button" class="case-filter" data-filter="platform">Plateforme / PRD</button>
<button type="button" class="case-filter" data-filter="security">Sécurité et conformité</button>
<button type="button" class="case-filter" data-filter="competitive">Analyse comparative</button>
</div>

<div class="case-card" data-tags="platform" markdown="1">

### [PRD d'une plateforme de connectivité]({{ "/fr/case-studies/connectivity-platform-prd/" | relative_url }})
*Exercice illustratif · ~7 min de lecture · PRD · Plateforme · Exigences · Indicateurs*

Une plateforme fictive de gestion des équipements définie
de bout en bout : personas, cas d'usage, exigences fonctionnelles et non
fonctionnelles, indicateurs de succès, déploiement par phases, risques et
questions ouvertes.

</div>

<div class="case-card" data-tags="pricing" markdown="1">

### [Fixer le prix d'un appareil connecté sans fragiliser les partenaires de distribution]({{ "/fr/case-studies/product-pricing-connected-hardware/" | relative_url }})
*Exercice illustratif · ~5 min de lecture · Tarification · Paliers · Marge · Partenaires*

Exercice fictif de tarification d'un équipement connecté : structure des coûts, paliers selon le volume, les partenaires et les fonctionnalités, prix plafond imposé par la concurrence, simulations de scénarios extrêmes et règles encadrant les remises.

</div>

<div class="case-card" data-tags="security platform" markdown="1">

### [Sécurisé dès la conception, ouvert par défaut]({{ "/fr/case-studies/secure-open-metering-module/" | relative_url }})
*Exercice illustratif · ~6 min de lecture · Cybersécurité RED · CRA · OMS/LoRaWAN · Interopérabilité*

Un module fictif de comptage d'eau préparé aux exigences
européennes de sécurité des produits et à la collecte ouverte en réseau fixe, sans
épuiser son budget d'autonomie.

</div>

<div class="case-card" data-tags="platform" markdown="1">

### [Les données dès la conception]({{ "/fr/case-studies/data-by-design/" | relative_url }})
*Exercice illustratif · ~6 min de lecture · Qualité des données · Événements · Analyse · Exigences*

Spécifier ce qu'un module de comptage fictif doit enregistrer
(niveaux de granularité, événements locaux, indicateurs de qualité,
rattrapage) pour que les analyses de l'opérateur transforment les relèves
en recherches de fuites et en décisions de maintenance.

</div>

<div class="case-card" data-tags="competitive pricing" markdown="1">

### [Analyse comparative publique : trois purificateurs d'air, trois stratégies]({{ "/fr/case-studies/public-teardown-air-purifiers/" | relative_url }})
*Exercice sur sources publiques · ~6 min de lecture · Analyse · Tarification · Concurrence*

IKEA, Xiaomi et Levoit comparés sur leurs
seules spécifications publiées : normalisation du CADR, économie des filtres,
connectivité, et les décisions que l'analyse éclairerait.

</div>

<div class="case-card" data-tags="pricing lifecycle" markdown="1">

### [Lancer un appareil connecté pour la maison]({{ "/fr/case-studies/connected-device-launch/" | relative_url }})
*Exercice illustratif · ~4 min de lecture · Lancement · Autonomie · Tarification*

Exigences, arbitrages d'autonomie, logique de
tarification et séquencement du lancement pour un capteur fictif sur batterie.

</div>

<div class="case-card" data-tags="lifecycle" markdown="1">

### [Guide de migration de fin de vie]({{ "/fr/case-studies/end-of-life-migration-playbook/" | relative_url }})
*Exercice illustratif · ~6 min de lecture · Fin de vie · Migration · Stocks*

Retirer un appareil fictif de première génération
pendant la montée en puissance de son successeur : planification de la
transition, risque lié aux stocks, communication client — avec une checklist
de migration téléchargeable.

</div>

<div class="case-card" data-tags="lifecycle" markdown="1">

### [Quand un composant critique disparaît]({{ "/fr/case-studies/component-obsolescence-response/" | relative_url }})
*Exercice illustratif · ~6 min de lecture · Obsolescence · Business case · Risque*

La production d'un capteur fictif approvisionné par un fournisseur unique s'arrête :
mesurer le temps disponible, comparer cinq options de réponse, structurer le
business case, et concevoir le prochain produit sans obsolescence subie.

[English version]({{ "/case-studies/" | relative_url }})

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
