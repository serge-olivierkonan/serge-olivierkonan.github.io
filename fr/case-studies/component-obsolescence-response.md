---
layout: page
title: "Quand un composant critique disparaît"
description: "Simulation fictive de la réponse à l'obsolescence d'un composant dans un appareil connecté : analyse des options, structure du business case et gestion des risques."
permalink: /fr/case-studies/component-obsolescence-response/
lang: fr
---

> **Exercice illustratif.** Le produit, le fournisseur, les chiffres et les
> résultats présentés dans cette étude de cas sont fictifs, créés pour
> démontrer une méthode de gestion de produit. Elle ne décrit le travail
> d'aucun employeur.

# Quand un composant critique disparaît

> **En bref** — **Problème :** un composant critique à source unique est abandonné et le stock s'épuise en quelques mois. **Mon rôle :** chef de produit responsable de la réponse. **Décisions clés :** comparer achat de couverture finale, reconception et requalification, et construire un plan de transition. **Pertinent pour :** gestion du cycle de vie, risque d'approvisionnement et continuité du portefeuille.

**Scénario :** le capteur fictif « AirSense Two » de mes études de cas
précédentes dépend d'un élément de mesure de la qualité de l'air en source
unique. Le fournisseur fictif annonce sa fin de vie : dernières commandes
dans 90 jours, livraison finale six mois plus tard. Le stock actuel et les
commandes confirmées couvrent environ cinq mois de la demande inventée de
8 000 unités par mois. Un capteur de remplacement existe, mais il nécessite
des modifications de la carte, un travail de calibration du firmware et une
requalification.

> L'obsolescence d'un composant peut tuer une ligne de produits en bonne
> santé. Le rôle du chef de produit est de transformer une urgence en
> décision — avec des options, des chiffres et un plan de transition —
> avant l'épuisement du stock.

## Premier réflexe : mesurer le temps disponible

Avant de débattre des solutions, établir trois faits :

1. **Couverture :** stock et commandes confirmées ÷ demande mensuelle =
   mois de visibilité (ici, environ cinq).
2. **Délais :** date limite de dernière commande, livraison finale, durée de
   reconception, durée de qualification, impact sur la certification.
3. **Exposition :** chiffre d'affaires et marge en risque par mois de
   rupture, plus les engagements contractuels ou de distribution qui ne
   peuvent pas glisser.

Dans ce scénario, le calcul est sans appel : un parcours de reconception et
de qualification estimé à sept mois ne peut pas aboutir dans une fenêtre de
cinq mois. Quelle que soit la réponse à long terme, un **pont** est donc
nécessaire. Identifier cet écart tôt, c'est ce qui distingue une transition
maîtrisée d'une crise.

## Analyse des options

| Option | Ce que cela signifie | Structure de coûts (inventée) | Risque principal |
|---|---|---|---|
| A. Dernier achat uniquement | Acheter suffisamment d'anciens capteurs pour couvrir la vie restante du produit | Stock ponctuel important ; risque de stockage et de dépréciation | Erreur de prévision de la demande ; trésorerie immobilisée ; toujours en source unique |
| B. Reconception vers le capteur de remplacement | Carte + firmware + requalification | Coût ponctuel d'ingénierie et de qualification ; évolution possible du coût unitaire | Dérive du planning ; différences de performance perceptibles par les clients |
| C. Reconception en double source | Qualifier deux capteurs de remplacement de fournisseurs différents | Coût ponctuel le plus élevé ; deux parcours de qualification | Complexité ; volumes partagés qui affaiblissent les prix |
| D. Accélérer la génération suivante | Avancer le produit successeur et retirer celui-ci plus tôt | Perturbation maximale ; migration des partenaires et des clients sous pression temporelle | Successeur pas prêt ; le problème se répète à plus grande échelle |
| E. Pont + reconception (A allégé + B) | Dernier achat modeste pour couvrir la fenêtre de reconception, puis bascule | Équilibré : stock limité, un seul programme d'ingénierie | Exige une exécution disciplinée sur les deux volets |

## Recommandation dans le scénario : E, avec C comme objectif de conception

Acheter un stock de transition pour environ trois mois supplémentaires —
assez pour couvrir la fenêtre de reconception avec une marge de sécurité,
pas assez pour devenir un problème d'entrepôt — et reconcevoir vers le
capteur de remplacement, en disposant la carte de sorte qu'une seconde
source puisse être qualifiée plus tard sans nouvelle reconception. L'option D
est rejetée : accélérer un successeur sous la contrainte échange un problème
de composant contre un problème de produit. L'option A seule est rejetée
parce qu'elle convertit un risque d'approvisionnement en pari sur les stocks
fondé sur une prévision de demande.

## Structure du business case

Un dossier prêt pour la direction tient en quelques pages s'il répond, dans
l'ordre, aux questions suivantes :

1. **Problème et échéance** — ce qui prend fin, quand, et ce qu'une rupture
   coûterait par mois (chiffres inventés, clairement identifiés comme tels
   dans l'exercice).
2. **Options comparées** — coût ponctuel, impact sur le coût unitaire,
   planning, risque et effet sur les clients pour chaque option du tableau
   ci-dessus.
3. **Recommandation et plan de transition** — quantités, dates relatives à
   la date limite de dernière commande et jalons de décision.
4. **Risques et mesures d'atténuation** — le registre ci-dessous.
5. **Ce qui doit être décidé, et pour quand** — parce que la date limite de
   dernière commande fait de « décider plus tard » une décision par défaut.

## Registre des risques (extrait)

| Risque | Mesure d'atténuation |
|---|---|
| Performance du capteur de remplacement différente (précision, dérive, temps de chauffe) | Comparaison précoce sur banc par rapport à l'ancien composant ; plan de calibration dans le firmware ; revue des spécifications côté client avant engagement |
| Glissement de la qualification ou de la certification | Stock de transition dimensionné avec marge ; parcours de test parallèles ; revues de jalons hebdomadaires |
| Pic de demande pendant la fenêtre de transition | Règles d'allocation convenues à l'avance avec les Ventes ; quantité du dernier achat revue à la date limite de commande, pas avant |
| Livraison finale du fournisseur incomplète ou en retard | Allocation confirmée par écrit ; livraisons fractionnées ; stock de sécurité détenu séparément du stock de production |
| Achats de panique ou perte de confiance des routes de distribution | Communication proactive : le plan de continuité d'abord, les dates ensuite, aucune surprise |

## Rythme d'exécution

Revue transversale hebdomadaire (ingénierie, supply chain, opérations,
ventes, support) autour de trois chiffres : la couverture du stock de
transition en semaines, l'état des jalons de reconception et la demande
prévisionnelle. Escalader sur les écarts, pas sur le calendrier. La
communication client suit la même règle qu'en fin de vie : le plan de
continuité d'abord, pour que le marché entende une solution avant d'entendre
un problème.

## Prévention : le vrai livrable

La réponse à l'obsolescence la moins chère est celle conçue à l'avance :

- **Double source pour les composants critiques** dès la conception, ou au
  minimum une conception permettant une seconde source (empreinte,
  abstraction dans le firmware).
- **Suivi du cycle de vie** de la nomenclature : revues du statut des
  fournisseurs à cadence fixe, avec vérification des années
  d'approvisionnement pour les composants en source unique.
- **Couches d'abstraction** dans le firmware, pour qu'un changement de
  capteur soit une tâche de calibration, pas une réécriture.
- **Délais de préavis contractuels** négociés avant d'en avoir besoin.

## Réflexion

L'obsolescence n'est pas un coup de malchance ; c'est un événement programmé
que l'on voit venir ou non. La contribution du chef de produit est rarement
technique — elle consiste à mesurer honnêtement le temps disponible, à
forcer les options sur une seule page et à obtenir une décision pendant
qu'il existe encore des options.

## Compétences démontrées

Gestion des risques · Analyse des options et business case · Collaboration
avec la supply chain · Planification et plan de transition · Communication
avec les parties prenantes · Conception pensée pour le cycle de vie
