---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

Le groupe 6.2 conçoit un système automatique de dosage de liquides à UniLaSalle Amiens (2026–2027), sur deux semestres et plus de 100 heures. La machine doit préparer une boisson à partir d’une recette, distribuer le volume prévu pour chaque ingrédient et acheminer le gobelet jusqu’à sa mise à disposition.

## Usages attendus

- Choisir une recette existante ou composer une boisson depuis l’interface homme-machine (IHM) ou depuis le site web local.
- Contrôler le badge RFID et le crédit avant débit. L’IHM indique le résultat du paiement, le solde restant et l’état de préparation.
- Retirer les recettes qui dépendent d’une bouteille vide. Le stock est estimé à partir des volumes distribués, sans mesure directe du niveau.
- Accueillir plusieurs utilisateurs sur le site local et traiter leurs demandes web dans l’ordre d’arrivée.

## Exigences de la machine

| Fonction | Résultat attendu |
| --- | --- |
| Dosage | Six pompes distribuent les volumes demandés. La tolérance de dosage reste à fixer. |
| Acheminement | Le convoyeur et le plateau rotatif déplacent le gobelet. Aucun dosage si le gobelet est absent ou mal positionné. |
| Porte | L’automate commande la porte. Un capteur vérifie l’absence d’obstacle avant la fermeture. |
| Stock | L’automate conserve une estimation locale des six niveaux ; le seuil d’alerte et la méthode de réapprovisionnement restent à confirmer. |
| Information | L’IHM affiche la préparation et le paiement ; les LEDs signalent l’état de la machine. |
| Habillage | L’apparence doit pouvoir s’adapter à l’espace d’accueil. |

## Architecture prévue par le cahier des charges V3

L’**ESP32 Web** reçoit les commandes locales et gère leur file d’attente. L’**ESP32 Autorisation** gère la lecture RFID, la vérification des crédits et la transmission à l’**automate**. L’automate pilote la machine et échange avec l’**IHM**, qui reste un point de commande distinct du site web. Voir la page [Conception]({{ '/conception/' | relative_url }}).

L’arbitrage entre deux commandes Web et IHM simultanées, le traitement des erreurs et les critères chiffrés d’acceptation doivent être validés en équipe.

## Livrables attendus

- Système physique de dosage, recettes paramétrées et personnalisables, détection du gobelet et commande des actionneurs.
- Jumeau numérique NX MCD pour simuler le cycle et visualiser l’état du système.
- Cahier des charges fonctionnel, comparaison des solutions, planning Gantt, répartition des tâches, budget et liste d’achats.
- Dépôt Git, site de documentation et présentation de soutenance avec une vidéo de deux minutes.

La maquette et les simulations ne valent pas validation sur la machine.

## Fonctions et critères détaillés

Les classes de flexibilité F0/F1 reprennent le tableau déjà documenté par le groupe. Les valeurs à mesurer restent à valider.

| Fonction | Critère | Niveau attendu | Flexibilité |
| --- | --- | --- | --- |
| FP1 : préparer une boisson | Dosage des ingrédients | Les six pompes délivrent les volumes de la recette ; calibrage par essais. | F0 |
| FP2 : suivre la consommation | Volume consommé par liquide | Enregistrer les mL distribués, sans capteur de niveau dans les bouteilles. | F0 |
| FP3 : prévenir l’utilisateur | Alerte de niveau bas | Alerter avant épuisement estimé ; seuil à définir. | F1 |
| FP4 : identifier l’utilisateur | Lecture RFID | Reconnaître la carte autorisée ; vérifier le crédit avant débit. | F1 |
| FP5 : sélectionner une recette | Recettes disponibles | Plusieurs recettes sélectionnables depuis l’IHM. | F0 |
| FP6 : créer une recette | Composition depuis l’IHM | Créer une recette à partir des liquides disponibles. | F1 |
| FP7 : garantir le dosage | Précision | Tolérance à fixer, puis à vérifier par essais. | F0 |
| FC1 : déplacer le verre | Plateau et convoyeur | Un moteur pour le plateau et un ou deux envisagés pour le convoyeur. | F1 |
| FC2 : détecter le verre | Présence et position | Aucun versement si le verre est absent ou mal positionné. | F0 |
| FC3 : commander la porte | Ouverture et fermeture | Commande de la porte et contrôle d’absence d’obstacle avant fermeture. | F0 |
| FC4 : commander la machine | Pilotage des actionneurs | L’automate commande les pompes, les moteurs et la porte. | F0 |
| FC5 : informer l’utilisateur | Signalisation lumineuse | Les LEDs indiquent l’état de la machine. | F1 |
| FC6 : communiquer avec le Web | Échanges entre les modules | Deux ESP32, Web et Autorisation ; valider les échanges avec l’automate. | F1 |
| FC7 : adapter l’apparence | Habillage | Conception adaptable à l’espace d’accueil. | F1 |
| FC8 : simuler le système | Jumeau NX MCD | Tester le cycle complet et visualiser son état. | F1 |
