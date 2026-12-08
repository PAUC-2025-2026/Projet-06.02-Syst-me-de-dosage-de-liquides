---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

Le groupe 6.2 conçoit un système automatique de dosage de liquides à UniLaSalle Amiens (2026–2027). La machine doit préparer une boisson à partir d’une recette, distribuer le volume prévu pour chaque ingrédient et acheminer le gobelet jusqu’à sa mise à disposition.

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
