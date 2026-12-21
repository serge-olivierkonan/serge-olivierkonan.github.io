---
layout: page
title: "Sécurisé dès la conception, ouvert par défaut"
description: "Exercice fictif de préparation d'un module de comptage d'eau connecté à la cybersécurité RED, au Cyber Resilience Act et à l'interopérabilité OMS sur LoRaWAN."
permalink: /fr/case-studies/secure-open-metering-module/
lang: fr
---

> **Exercice illustratif.** Le produit, les chiffres et les résultats de cette
> étude de cas sont fictifs, créés pour démontrer une méthode de gestion de
> produit à partir de réglementations et de standards publics. Elle ne décrit
> le travail d'aucun employeur.


> **En bref :** **Problème :** combiner interopérabilité ouverte, exigences européennes de sécurité des produits et longue autonomie dans un seul module. **Mon rôle :** chef de produit du module. **Décisions clés :** traiter sécurité, interopérabilité et autonomie comme une seule décision de conception précoce, avec une checklist de préparation. **Pertinent pour :** sécurité des produits, conformité européenne et comptage intelligent.

**Scénario :** l'« AquaLink One » fictif est un module clipsable étanche, sur
batterie, qui transforme un compteur d'eau mécanique en point de données
connecté. Vendu aux opérateurs de réseaux d'eau par l'intermédiaire d'un réseau de
  distributeurs. Trois exigences
en tension : passer d'une relève mobile propriétaire à une collecte en réseau
fixe ouverte, répondre à des attentes européennes croissantes en matière de
sécurité des produits, et protéger une longue durée de vie sur le terrain avec une
seule batterie.

> La conformité n'est pas un test de fin de parcours. Pour un module connecté,
> sécurité, interopérabilité et autonomie forment une seule décision de conception,
> prise tôt ou payée tard.

## Trois horloges

1. **Horloge d'interopérabilité.** Données multi-fournisseurs attendues :
   sémantique OMS sur LoRaWAN pour la collecte en réseau fixe, relève mobile
   wM-Bus en secours pendant la migration et les trous de couverture.
2. **Horloge de sécurité.** Exigences RED en matière de cybersécurité et
   préparation au Cyber Resilience Act : conception sécurisée, gestion des
   vulnérabilités, documentation technique et support du cycle de vie, au-delà
   de la seule performance radio.
3. **Horloge d'autonomie.** Chaque trame, chaque réémission, chaque alarme et
   chaque session de configuration dépense le même budget d'énergie fini qui
   détermine la durée de vie sur le terrain.

Nommer ces trois horloges dans le document d'exigences évite un échec
classique : un module qui réussit les tests radio, puis découvre trop tard les
preuves de sécurité, la sémantique d'intégration ou la modélisation
d'autonomie.

## Étape 1 : relier obligations et exigences

Premier artefact : un tableau de traçabilité, pas une présentation. Chaque
obligation publique devient une exigence produit avec un responsable et un
type de preuve : spectre radio, CEM et sécurité ; protection du réseau ;
protection des données personnelles ; protection contre la fraude ; processus de réception des signalements et de divulgation des
  vulnérabilités ; processus d'inventaire des
composants et logiciels ; documentation technique ; période de support et
communication de fin de support.

Le rôle du chef de produit : garder ce tableau honnête. « Conforme » n'est pas
une exigence. Une exigence dit ce que le produit doit faire, dans quelles
conditions, et comment l'équipe le prouvera.

## Étape 2 : modéliser les menaces sur tout le cycle de vie

Un module de comptage a une vie longue et physique. Le modèle de menaces
fictif la suit de bout en bout : mise en service en usine, transfert de clés
vers le distributeur ou son prestataire, installation et activation,
fonctionnement normal, gestion des alarmes, changement de configuration,
transfert de propriété, désinstallation et élimination.

À chaque étape : quel actif est exposé, qui pourrait l'attaquer, quel impact
sur la facturation, la vie privée, la confiance réseau ou les opérations
terrain, et quel contrôle est proportionné pour un appareil basse
consommation ? La dépense de sécurité reste ainsi concentrée là où se trouve
réellement le risque.

## Étape 3 : écrire le contrat d'interopérabilité

Les standards ouverts échouent dans les détails. Le contrat
d'interopérabilité fictif définit les points de données OMS et leurs unités,
la sémantique des alarmes, le comportement de l'horloge, les rôles de gestion des
clés, l'adhésion et la réadhésion au réseau, le comportement en relève mobile
de secours, et ce qu'un système central tiers doit recevoir pour facturer et
exploiter sans couche de traduction du fournisseur.

Les tests de conformité sont nécessaires, pas suffisants. Le plan inclut aussi
des tests d'intégration multi-fournisseurs : autre serveur réseau, autre
système central, autre outil de relève mobile. L'interopérabilité se prouve
aux interfaces, pas dans le laboratoire d'un seul fournisseur.

## Étape 4 : protéger le budget d'autonomie

La richesse des données est un choix produit avec un prix en énergie.
Conception fictive en niveaux de cadence : données de consommation de routine
à un rythme soutenable, alarmes priorisées quand les conditions terrain
comptent, limites strictes de réémission pour qu'un problème de couverture ne
consomme pas silencieusement des années de batterie.

Le modèle d'autonomie est une prévision vivante. Les essais sur le terrain mesurent
nombre de trames, taux de réémission, exposition thermique et fréquence des
alarmes par rapport au modèle ; le chef de produit pilote l'examen des écarts avant l'écriture des promesses de lancement.

## Étape 5 : concevoir les preuves

Preuves planifiées avant le début des tests : traçabilité des exigences,
rapports de test, processus d'inventaire des composants et logiciels,
registres de tri des vulnérabilités, documentation de sécurité client, guides
d'installation et formulation de fin de support. Assemblées après coup, les preuves transforment les lacunes en risque de retard.

## Arbitrages

| Tension | Décision fictive | Pourquoi |
|---|---|---|
| Protocole propriétaire ou standards ouverts | Standards ouverts d'abord, AMR/AMI hybride | Les distributeurs achètent des écosystèmes et des options de sortie, pas seulement des appareils |
| Données fréquentes ou autonomie | Niveaux de cadence et alarmes priorisées | Valeur facturation et fuite sans dépenser la durée de vie en trames de routine |
| Capacité de sécurité ou coût unitaire | Sécurité dans les exigences, contrôles proportionnés | Restaurer la confiance après coup coûte plus cher que la concevoir dès le
  départ |
| Conception mondiale unique ou variantes régionales | Socle commun, variantes seulement si le spectre ou l'approbation l'impose | La complexité est un coût de cycle de vie, pas seulement de lancement |
| Périmètre de certification ou calendrier | Plan de preuves avant réservation des tests | Les preuves tardives déplacent les dates plus que l'ingénierie tardive |

## Indicateurs de succès dans le scénario

Taux de réussite de la conformité et de l'intégration, délai d'intégration d'un nouveau
système central, latence des alarmes, écart du modèle d'autonomie en essais sur le terrain, délai de tri des vulnérabilités, exhaustivité de la documentation, et part des
compteurs encore lisibles en relève mobile pendant les coupures du réseau
fixe.

## Calendrier réglementaire public

Jalons publics génériques uniquement, sans affirmation de statut produit :
exigences RED en matière de cybersécurité applicables depuis le 1er août 2025 ;
signalement des vulnérabilités et incidents au titre du Cyber Resilience Act à
partir du 11 septembre 2026 ; obligations principales du CRA à partir du
11 décembre 2027.

[Télécharger la checklist de préparation à la conformité]({{ "/assets/downloads/security-interoperability-readiness-checklist-fr.pdf" | relative_url }})

## Enseignements

- Sécurité, interopérabilité et autonomie appartiennent à la même conversation
  d'exigences.
- Un standard ouvert est un contrat ; tester les interfaces avec d'autres
  fournisseurs.
- Des preuves conçues tôt protègent le calendrier.
- L'AMR/AMI hybride est une stratégie de migration, pas un arbitrage :
  avancer au rythme du distributeur sans remplacer les compteurs installés.
