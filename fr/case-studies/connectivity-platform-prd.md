---
layout: page
title: "PRD : plateforme de connectivité"
description: "Exemple fictif de document d'exigences produit (PRD) pour une plateforme de gestion des équipements : personas, cas d'usage, exigences, indicateurs et déploiement."
permalink: /fr/case-studies/connectivity-platform-prd/
lang: fr
---

> **Exercice illustratif.** La plateforme, l'entreprise, les utilisateurs et les
> chiffres de ce document sont fictifs, créés pour illustrer une méthode de
> gestion de produit. Il ne décrit ni les produits ni les plans d'un employeur.


> **En bref :** **Problème :** les équipements sur le terrain tombent en panne en silence et le support n'a aucune vue du parc. **Mon rôle :** chef de produit plateforme. **Décisions clés :** définir personas, cas d'usage, exigences fonctionnelles et non fonctionnelles, indicateurs de succès et déploiement par phases. **Pertinent pour :** plateformes IoT et gestion des équipements.

**Produit :** « FleetLink », une plateforme fictive de gestion des équipements pour
la famille de capteurs AirSense de mes études de cas précédentes, utilisée par
les installateurs, les équipes support et les gestionnaires de portefeuille pour
mettre en service les appareils, surveiller la santé du parc et gérer le firmware et
la configuration à distance.

> Le matériel est livré une fois ; la connectivité est une promesse que l'on
> tient chaque jour ensuite. Ce PRD définit la plateforme qui la tient.

## 1. Problème

Les appareils sur le terrain tombent en panne silencieusement : les batteries
s'épuisent, la connectivité se perd, le firmware vieillit, les configurations
dérivent. Sans vision d'ensemble offerte par une plateforme, chaque problème
est découvert par une réclamation client ou une visite d'installateur — les deux modes de détection les plus coûteux qui soient. FleetLink existe
pour rendre la santé du parc visible et exploitable avant que les clients ne
s'en aperçoivent.

## 2. Objectifs et hors-périmètre

**Objectifs**

- Mettre en service un nouvel appareil en moins de cinq minutes, dès la première
  tentative, par un installateur sans formation spécialisée.
- Détecter une panne silencieuse d'appareil dans un délai d'un cycle de
  remontée des données et l'acheminer vers le bon responsable, avec le contexte nécessaire.
- Déployer les changements de firmware et de configuration en toute sécurité :
  de manière progressive, réversible et observable.
- Donner à la gestion de portefeuille une vision fiable du parc installé :
  versions, santé, géographie, étape du cycle de vie.

**Hors-périmètre**

- Application mobile pour le client final (produit distinct, PRD distinct).
- Facturation, abonnements ou e-commerce.
- Remplacement du CRM ou du système de tickets ; FleetLink s'y intègre.

## 3. Personas

| Persona | Tâche à accomplir | Résultat attendu |
|---|---|---|
| Installateur | Mettre les appareils en service rapidement sur site | L'appairage réussit du premier coup ; des messages d'erreur clairs quand ce n'est pas le cas |
| Agent support | Diagnostiquer un appareil sans se déplacer sur site | Un seul écran : dernier contact, batterie, firmware, configuration, historique |
| Responsable des opérations | Maintenir le parc en bonne santé à grande échelle | Une file d'exceptions, pas des données brutes ; des actions en masse avec garde-fous |
| Gestionnaire de portefeuille | Planifier le cycle de vie et les migrations | Une vision du parc installé par version, âge et santé |
| Responsable sécurité | Faire confiance à la plateforme pour les identifiants des appareils | Accès au moindre privilège, piste d'audit, rotation des identifiants |

## 4. Cas d'usage clés

1. **Mise en service.** L'installateur scanne le code d'un appareil, l'assigne à
   un site et à un client, confirme l'arrivée des premières données, puis
   repart. Objectif : moins de cinq minutes, sans ordinateur portable.
2. **Détection des pannes silencieuses.** Un appareil manque sa fenêtre de
   remontée des données attendue ; la plateforme lève une exception avec le dernier état
   connu et les causes probables, assignée au support ou à l'installateur de
   référence.
3. **Déploiement progressif du firmware.** Diffusion à 1 % du parc,
   surveillance des indicateurs de santé par rapport à un groupe témoin,
   extension par étapes, arrêt automatique en cas de dépassement des seuils de
   régression, retour arrière si nécessaire.
4. **Changement de configuration.** Envoi d'une modification de l'intervalle de
   remontée des données à un segment défini (par modèle, région ou client), avec aperçu
   des appareils concernés et confirmation de l'état appliqué pour chaque
   appareil.
5. **Rapports du cycle de vie.** Vision du portefeuille des appareils par
   génération, firmware, santé de la batterie et horizon de support, qui sert de base à la
   planification de fin de vie.

## 5. Exigences fonctionnelles (extrait)

- Registre des appareils avec identité, modèle, génération, site, client,
  installateur et étape du cycle de vie ; import en masse et accès par API.
- Parcours de mise en service avec scan de code, détection des doublons et
  récupération guidée en cas d'erreur.
- Surveillance de la santé : dernier contact, tendance de la batterie, qualité
  du signal, compteurs d'erreurs ; règles d'exception avec niveau de gravité et
  responsable désigné.
- Service de mise à jour à distance : déploiement progressif, critères d'arrêt
  automatique, retour arrière, confirmation de l'état appliqué par appareil.
- Gestion de la configuration : configurations versionnées, ciblage par
  segment, aperçu et audit de chaque changement.
- Accès basé sur les rôles (installateur, support, opérations, portefeuille,
  administrateur) avec isolation des données par client.
- Intégrations : système de tickets (création/mise à jour à partir des
  exceptions), CRM (synchronisation des clients et des sites), export de
  données/API pour l'analytique.
- Journal d'audit complet : qui a changé quoi, quand, sur quels appareils.

## 6. Exigences non fonctionnelles

- **Sécurité :** identifiants uniques par appareil, transport chiffré, rotation
  et révocation des identifiants, rôles au moindre privilège, piste d'audit. La
  revue de sécurité est une condition de lancement, pas un suivi ultérieur.
- **Fiabilité :** objectif de disponibilité de la plateforme défini avec les
  opérations ; les services tournés vers les appareils se dégradent en douceur :
  les appareils continuent de mesurer et de mettre en mémoire tampon quand la
  plateforme est injoignable.
- **Passage à l'échelle :** conçue pour un parc installé d'un ordre de grandeur supérieur
  au parc fictif de lancement, sans refonte de l'architecture.
- **Confidentialité :** ne collecter que le minimum de données d'appareils et de
  sites nécessaire aux cas d'usage ci-dessus ; durées de conservation définies
  par type de données ; données client isolées, exportables et supprimables sur
  demande.

Côté interopérabilité, les API documentées et les protocoles standard sont
préférés aux raccourcis propriétaires, afin que les systèmes partenaires
puissent s'intégrer sans développement sur mesure.

## 7. Indicateurs de succès

| Indicateur | Pourquoi il compte |
|---|---|
| Taux de réussite de la mise en service et temps médian | L'expérience installateur est la porte d'entrée de l'adoption |
| Temps moyen de détection des pannes silencieuses | La promesse centrale de la plateforme |
| Taux de réussite / de retour arrière des déploiements de firmware | La sécurité du changement à grande échelle |
| % du parc sous firmware supporté | Hygiène du cycle de vie et de la sécurité |
| Tickets de support résolus sans visite sur site | Impact sur les coûts et l'expérience client |
| Âge de la file d'exceptions par niveau de gravité | La capacité des opérations à suivre le rythme |

Indicateurs garde-fous : taux d'erreur de mise en service par cohorte
d'installateurs, volume d'alertes pour 1 000 appareils (fatigue d'alerte) et
coût de la plateforme par appareil et par mois.

## 8. Plan de déploiement

1. **Pilote** avec une petite cohorte d'installateurs et une génération
   d'appareils ; critères de succès convenus à l'avance (temps de
   mise en service, temps de détection).
2. **Extension** à tous les installateurs et toutes les générations ;
   intégration au système de tickets activée.
3. **Durcissement :** automatisation du déploiement progressif, remontée des données du
   cycle de vie, API pour les partenaires.
4. **Optimisation :** alertes prédictives de batterie et de santé, une fois
   l'historique suffisant pour être honnête sur la précision.

Chaque phase fait l'objet d'une revue de fin de phase au regard des indicateurs
ci-dessus ; le périmètre de la phase suivante est replanifié à partir des
preuves, et non de l'optimisme de la feuille de route initiale.

## 9. Risques et questions ouvertes

- **Fatigue d'alerte :** une détection sans priorisation devient du bruit.
  Atténuation : niveaux de gravité, responsables désignés et indicateur
  garde-fou dès le premier jour.
- **Adoption par les installateurs :** si la mise en service est plus lente que
  l'ancienne méthode, il sera contourné. Atténuation : piloter avec de vrais
  installateurs, mesurer le temps honnêtement.
- **Cycle de vie des identifiants :** mise en service, rotation, révocation et
  transfert d'appareil entre clients doivent être conçus avant le lancement, pas
  bricolés après.
- **Questions ouvertes :** Quels supports de connectivité doivent être pris en
  charge au lancement plutôt que plus tard ? Quelle conservation des données les
  clients exigent-ils contractuellement ? Qui est responsable des exceptions pour
  les appareils dont l'installateur a quitté le réseau ?

## 10. Réflexion

Un PRD de plateforme est le point de rencontre de la gestion de produit
matérielle et logicielle : budgets de batterie, comportement radio et réalité des installateurs
d'un côté ; identité, sécurité, API et données de l'autre.

La discipline est la même que dans mes cas matériel — des arbitrages
explicites, des objectifs
mesurables et un hors-périmètre écrit avant que le périmètre ne l'écrive pour
vous.

## Compétences démontrées

Réflexion sur les produits de plateforme · Rédaction de PRD · Définition des personas et cas
d'usage · Conception d'indicateurs et de garde-fous · Exigences de sécurité et
de confidentialité · Planification de déploiement progressif
