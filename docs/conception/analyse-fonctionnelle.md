---
layout: default
title: Analyse fonctionnelle
parent: Conception
nav_order: 4
permalink: /conception/analyse-fonctionnelle/
---

# Analyse fonctionnelle

**Annexe du 9 décembre 2026.** Ce document détaille les fonctions de chaque sous-système et propose une évolution de l’architecture. Le cahier des charges V3 reste la référence tant que le groupe n’a pas validé ces écarts.

[Consulter ou télécharger le PDF]({{ '/assets/analyse-fonctionnelle-projet.pdf' | relative_url }})

## Apports du document

| Partie | Précisions |
| --- | --- |
| Web et IHM | Choix ou personnalisation d’une boisson, file FIFO côté web, affichage de la préparation et du paiement sur l’IHM. |
| Automate et exécution | Liaison directe entre l’ESP32 Web et l’automate proposée ; module ESP Exécution dédié au convoyeur, au plateau et à la porte ; pompes commandées par l’automate. |
| Paiement | Module distinct pour le RFID et la signalisation ; vérification du crédit avant débit. |
| Administration | Suivi des stocks et des crédits, recharge des cartes, ajustement des prix et alertes. |
| Validation | Prévoir des essais par sous-système, des essais de défauts et un essai du cycle complet ; poursuivre Onshape et le jumeau numérique NX. |

## Points à valider en équipe

1. Confirmer le chemin des commandes et la répartition des actionneurs. La V3 fait transiter les commandes web par l’ESP32 Autorisation et attribue le pilotage des actionneurs à l’automate.
2. Fixer la priorité si le Web et l’IHM commandent en même temps. La file FIFO du web ne tranche pas ce cas. Harmoniser aussi le renvoi F_ESPA_1 et les messages SEND, ACK et FREE.
3. Définir où font foi les stocks et crédits entre automate, carte SD et serveur, et quoi faire en cas de coupure. Le stockage de mots de passe Wi-Fi en clair n’est pas une exigence validée.

Les fonctions décrites sont des objectifs de conception, pas des preuves de mise en service.
