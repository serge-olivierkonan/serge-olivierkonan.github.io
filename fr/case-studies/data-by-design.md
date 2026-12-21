---
layout: page
title: "Les données dès la conception"
description: "Exercice fictif de spécification des données qu'un module de comptage d'eau connecté doit enregistrer (granularité, événements, indicateurs de qualité, rattrapage) pour que les outils d'analyse de l'opérateur transforment les relèves en décisions."
permalink: /fr/case-studies/data-by-design/
lang: fr
---

> **Exercice illustratif.** Le produit, les chiffres et les résultats de cette
> étude de cas sont fictifs, créés pour démontrer une méthode de gestion de
> produit à partir de pratiques publiques du secteur. Elle ne décrit le
> travail d'aucun employeur.


> **En bref :** **Problème :** un opérateur achète des outils d'analyse, puis découvre que ses modules installés n'ont jamais enregistré les données dont ces outils ont besoin. **Mon rôle :** chef de produit du module. **Décisions clés :** spécifier les données comme un contrat produit (niveaux de granularité, détection d'événements dans le module, indicateurs de qualité, rattrapage après coupure) dans les limites du budget d'autonomie et de charge utile. **Pertinent pour :** comptage intelligent, exigences produit, produits de données.

**Scénario :** l'« AquaTrace One » fictif est un module clipsable étanche,
sur batterie, qui transforme un compteur d'eau mécanique en point de données
connecté. Le brief fictif vient d'un groupe d'opérateurs qui attend trois
résultats d'un même parc : des recherches de fuites plus précoces, des
interventions de maintenance planifiées avant que les pannes ne s'étendent,
et des preuves de facturation assez solides pour clore les litiges clients.
Aucun de ces résultats n'est une fonction radio. Chacun se décide dans ce que
le module enregistre, dans la façon dont il marque ces données, et dans ce
qui survit à une coupure réseau.

> Un outil d'analyse ne peut pas inventer des données que l'équipement n'a
> jamais capturées. Chaque enseignement qu'un opérateur voudra dans dix ans
> est une exigence que quelqu'un écrit, ou oublie d'écrire, aujourd'hui.

## Étape 1 : partir des décisions, pas des données

Le premier livrable est une liste de décisions, rédigée avec les équipes
d'exploitation de l'opérateur. Pour chaque décision, l'équipe nomme les
données requises et le coût d'une donnée reçue trop tard, ou jamais :

- **Recherche de fuites.** Quels comptes montrent une consommation continue
  sur plusieurs nuits, et quels secteurs affichent un débit de nuit minimal
  en hausse ?
- **Planification de la maintenance.** Quels équipements signalent une
  batterie qui faiblit, des réémissions radio répétées ou une dérive de
  capteur, regroupés pour qu'une tournée traite une rue, pas un compteur ?
- **Confiance dans la facturation.** L'opérateur peut-il prouver ce que le
  compteur a mesuré, quand il l'a mesuré, et si la valeur a été mesurée,
  estimée ou récupérée après une coupure ?

Travailler à rebours depuis les décisions évite un échec fréquent : un modèle
de données construit autour de ce qui était facile à transmettre, relu des
années plus tard par une équipe d'analyse qui réclame des champs jamais
inscrits aux exigences.

## Étape 2 : traiter la granularité comme une décision d'autonomie

Des données plus fines ne sont pas des données gratuites. Chaque trame
supplémentaire consomme de la charge utile, du temps radio et de la batterie.
La conception fictive utilise donc des niveaux de cadence plutôt qu'un rythme
unique pour tout :

- **Niveau facturation.** Un index quotidien, complet et prouvable, pour
  chaque compteur. Ce niveau n'est jamais sacrifié.
- **Niveau réseau.** Des profils de consommation horaires pour l'analyse par
  secteur, activés par secteur ou sur un échantillon tournant plutôt que sur
  tout le parc par défaut.
- **Niveau événement.** Des salves de relèves plus fines autour d'une fuite
  ou d'une anomalie suspectée, déclenchées par l'équipement ou demandées par
  la plateforme de tête de réseau, puis retour au rythme normal.

Le chef de produit est responsable de l'arithmétique énergétique derrière
ces niveaux. Un niveau qui ne tient pas dans le modèle d'autonomie sur le
papier ne tiendra pas dix hivers dans le sol.

## Étape 3 : détecter dans le module, expliquer dans la plateforme

Certains événements perdent leur valeur s'ils attendent une analyse
mensuelle. Le module détecte localement un ensemble restreint et délibéré :
débit continu sur une fenêtre définie, reflux, absence de débit sur une
longue période, et signaux de santé de l'équipement comme la batterie faible
et les échecs de transmission répétés.

La détection n'est que la moitié de l'exigence. Chaque événement emporte ses
preuves : le seuil qui l'a déclenché, les relèves qui l'entourent, et une
sensibilité réglable par l'opérateur, pas codée en dur par le fournisseur. La
plateforme peut alors réévaluer un événement au lieu de faire confiance à un
simple code d'alarme.

Le volume d'alarmes est un indicateur produit, pas un accident. Un parc qui
lève des milliers d'alarmes de mauvaise qualité apprend aux opérateurs à
toutes les ignorer. La conception plafonne donc les alarmes par millier de compteurs et suit le taux de fausses alarmes avec l'opérateur comme n'importe
quel autre indicateur de qualité.

## Étape 4 : faire de la qualité des données une partie des données

Les analyses échouent en silence sur des données qui semblent complètes mais
ne sont pas fiables. Le contrat de données fictif accompagne donc chaque
relève :

- **Horodatage à la capture**, pas à l'arrivée, avec un traitement de la
  dérive d'horloge défini dans les exigences.
- **Marques de provenance** distinguant les valeurs mesurées, estimées et
  récupérées, pour que facturation et analyses ne les traitent jamais comme
  équivalentes.
- **Signalement des séquences et des manques**, pour qu'un intervalle absent
  apparaisse comme un manque plutôt qu'interpolé en silence.
- **Rattrapage par stockage et retransmission**, avec une profondeur de
  conservation définie et un ordre de récupération explicite, pour qu'une
  coupure produise un arriéré connu, pas un trou définitif.

## Étape 5 : écrire le contrat de données, puis le versionner

Le module, la plateforme de tête de réseau, le système de facturation et les
outils d'analyse s'accordent sur un contrat écrit unique : points de données
et unités, résolution, codes d'événements et leur sémantique, indicateurs de
qualité, et ce que chaque consommateur peut supposer. Le contrat est
versionné, parce qu'un parc vit plus longtemps que n'importe quel modèle de
données. Les équipements de la génération suivante peuvent enregistrer davantage, mais le
contrat énonce ce que les générations plus anciennes garantissent, et les
analyses savent quelle génération a produit quelles données.

Un parc mixte est l'état normal d'un réseau d'eau, pas une exception. Une
spécification de données qui ne fonctionne que pour l'équipement le plus
récent est une spécification pour un parc qui n'existe pas.

## Arbitrages

| Tension | Décision fictive | Pourquoi |
|---|---|---|
| Granularité contre autonomie | Niveaux de cadence, salves événementielles | L'analyse du réseau sans sacrifier la durée de vie sur des trames de routine |
| Détection locale contre fausses alarmes | Ensemble d'événements restreint, preuves jointes, budget d'alarmes | Les opérateurs agissent sur les alarmes auxquelles ils font confiance |
| Profondeur de rattrapage contre mémoire et coût unitaire | Conservation définie, ordre de récupération explicite | Les coupures créent des arriérés, pas des trous définitifs |
| Modèle de données riche contre interopérabilité ouverte | Contrat aligné sur la sémantique des standards ouverts | Les opérateurs gardent le choix multi-fournisseurs et la possibilité de sortie |
| Cadence adaptative contre prévisibilité de la facturation | Adaptatif uniquement au-dessus du niveau facturation garanti | La souplesse ne mange jamais le minimum contractuel |

## Indicateurs de succès dans le scénario

Part des fuites confirmées signalées d'abord par les événements du module,
fausses alarmes par millier de compteurs et par mois, complétude des données
après coupure (part des manques récupérés par le rattrapage), temps
d'intégration du flux de données par un nouvel opérateur, écart du modèle
d'autonomie lors des essais sur le terrain, et part du parc qui remonte des données
sous la version courante du contrat.

## Leçons

- Spécifier les données depuis les décisions qu'elles doivent soutenir, et
  écrire cette liste avec les personnes qui agiront dessus.
- Granularité, alarmes et rattrapage sont des décisions d'autonomie déguisées
  en décisions de données.
- Une relève sans provenance est un passif déguisé en actif : marquer ce qui a
  été mesuré, estimé ou récupéré.
- Versionner le contrat de données comme le produit qu'il est, parce que le
  parc survivra à chacune de ses versions.
