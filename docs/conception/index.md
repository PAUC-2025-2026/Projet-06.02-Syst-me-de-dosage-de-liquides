---
layout: default
nav_order: 5
title: Conception
has_children: true
---

# Conception

Architecture prévue au cahier des charges V3. La maquette web, la simulation dans TIA Portal et les essais sur la machine sont trois niveaux distincts.

## Architecture globale

```mermaid
graph LR
    C[Client web] -->|Réseau local| W[ESP32 Web]
    W -->|SEND| A[ESP32 Autorisation]
    A -->|ACK ou FREE| W
    R[Lecteur RFID] --> A
    A -->|SEND| P[Automate]
    P -->|ACK ou FREE| A
    I[IHM] -->|Choix de la recette| P
    P -->|Disponibilité et états| I
    S[Capteurs du gobelet et de la porte] --> P
    P --> M[Convoyeur, plateau, porte et pompes]
```

| Sous-système | Rôle prévu |
| --- | --- |
| ESP32 Web (F_ESPW_1 à F_ESPW_5) | Héberger l’interface locale, recevoir les recettes et appliquer la règle FIFO : premier arrivé, premier traité. |
| ESP32 Autorisation (F_ESPA_1 à F_ESPA_4) | Associer le badge au client, vérifier le solde avant débit et transmettre la demande à l’automate. La base et le service d’administration restent à détailler. |
| IHM (F_IHM_1 à F_IHM_6) | Permettre le choix ou la création d’une recette, afficher disponibilité, préparation et paiement ; ne pas proposer une boisson qui dépend d’une bouteille vide. |
| Automate (F_PLC_1 à F_PLC_8) | Contrôler le cycle avec les capteurs, commander les actionneurs et estimer les six niveaux. |

## Échanges et décisions ouvertes

Sur chacune des deux liaisons, **SEND** transmet une demande, **ACK** confirme sa réception et **FREE** indique que le destinataire peut accepter une nouvelle demande. Un ACK ne signifie pas que la boisson a été préparée.

1. Choisir la règle d’arbitrage entre demandes Web et IHM simultanées.
2. Figer les champs de la commande et les états de retour ; préciser le traitement d’un délai dépassé, d’un redémarrage ou d’un doublon.
3. Préciser le moment du débit et la règle en cas de refus, d’interruption ou d’échec.
4. Fixer la tolérance de dosage et le seuil d’alerte sur les bouteilles.

## Sous-systèmes

- [Mécanique]({{ '/conception/mecanique/' | relative_url }}) : acheminement du gobelet, plateau, porte et intégration des pompes.
- [Électronique]({{ '/conception/electronique/' | relative_url }}) : alimentation, liaisons, raccordements et capteurs.
- **Automatisme, interfaces et jumeau numérique** : sources et preuves de validation à référencer dès qu’elles sont disponibles.
