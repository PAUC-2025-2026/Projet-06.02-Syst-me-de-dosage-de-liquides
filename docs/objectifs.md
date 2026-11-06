---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

L’objectif est de concevoir et de réaliser en groupe une machine fonctionnelle qui respecte certains critères : plusieurs recettes de "cocktails" doivent être paramétrées dans l'automate  et sélectionnables depuis l'IHM, créer une nouvelle recette depuis l'IHM, gérer les quantités dosées pour chaque liquide, détecter la position et la présence des verres, concevoir une machine esthétique, et réaliser un jumeau numérique permettant de tester le système complet. Ce projet mobilise plusieurs domaines, notamment la conception, l’automatisme et la programmation. La machine devra être capable de préparer des cocktails, en distribuant les quantités prévues pour chaque recette.

## Contexte

Ce projet pédagogique est réalisé par le groupe 6.2 dans le cadre de la formation d’ingénieur à UniLaSalle Amiens, pour l’année 2026-2027. Il porte sur la conception d’un système de dosage de liquides et s’inscrit dans un travail de plus de 100 heures réparties sur deux semestres.

Le groupe souhaite faciliter la préparation de cocktails composées de plusieurs liquides, en proposant une machine capable de distribuer les quantités prévues pour chaque recette.

## Problème et public cible

La préparation d’une boisson composée de plusieurs liquides demande de mesurer et de verser chaque ingrédient. Cette opération peut prendre du temps et rendre les quantités moins régulières d’une préparation à l’autre.

Le projet s’adresse aux personnes qui utiliseront la machine, notamment les étudiants et les utilisateurs autorisés. L'objectif est de leur permettre de choisir un mélange, puis d’obtenir une préparation réalisée selon une recette et une quantité définies. L’utilisateur doit également pouvoir suivre si les liquides nécessaires à sa préparation sont encore disponibles.

## Cahier des charges

### 1. Objectifs

Concevoir une machine capable de préparer des cocktails en dosant automatiquement plusieurs boissons, puis de déplacer le verre à l’aide d’un convoyeur et d’un plateau rotatif.

### 2. Fonctions attendues

- L’utilisateur s’identifie avec une carte RFID et choisit un cocktail depuis l’application ou l’IHM.
- La machine dose les boissons avec six pompes.
- Le système calcule le volume utilisé pour chaque boisson et met automatiquement à jour la quantité restante de chacun.
- L’application avertit l’utilisateur lorsqu’une boisson approche de l’épuisement. Cette estimation repose sur les doses distribuées, sans capteur de niveau dans les bouteilles.
- La machine détecte la présence et la position du verre. Aucun liquide ne doit être versé si le verre est absent ou mal positionné.
- Un servomoteur commande l’ouverture et la fermeture de la porte grâce à un mécanisme de piston.
- Des LEDs indiquent l’état de la machine.

### 3. Commande et matériel envisagés

- 6 pompes pour distribuer les boissons.
- 2 ou 3 moteurs : un pour le plateau rotatif et un ou deux pour le convoyeur.
- Un ou plusieurs capteurs pour détecter la présence et la position du verre.
- 1 servomoteur pour commander la porte.
- Des LEDs de signalisation.
- 1 lecteur RFID et 1 carte RFID.
- Un automate pour commander les pompes, les moteurs et la porte.
- Pour la communication avec l’application : 2 ESP32 C3 ou 1 Raspberry Pi. Le choix reste à définir.

### 4. Réglage et essais

Le nombre de tours de chaque pompe devra être déterminé par des essais pour obtenir le volume demandé pour chaque boisson. Les mesures permettront de vérifier la précision du dosage et d’estimer les quantités restantes dans les bouteilles. La précision attendue devra être définie.

### Livrables techniques

1. Plusieurs recettes sont paramétrées dans l’automate et sélectionnables depuis l’IHM.
2. L’utilisateur peut créer une nouvelle recette depuis l’IHM à partir des liquides disponibles.
3. La machine dose la quantité prévue pour chaque liquide. La précision attendue est à définir.
4. La machine détecte la présence et la position des verres. Aucun versement n’a lieu en l’absence d’un verre correctement placé.
5. La conception peut être adaptée à l’esthétique de différents bars, car la machine est visible par les clients.
6. Un jumeau numérique réalisé avec NX MCD permet de tester le système complet et d’afficher son état réel de fonctionnement.

### Gestion de projet

1. Le cahier des charges fonctionnel et l’analyse comparative des solutions sont validés par l’encadrant.
2. L’équipe établit un planning Gantt et répartit les tâches en précisant qui fait quoi. Ces éléments sont tenus à jour.
3. L’équipe chiffre le projet et établit la liste des achats en respectant le budget alloué. Les commandes sont passées au plus tôt.
4. Lors de la soutenance intermédiaire, l’équipe présente l’avancement, justifie ses choix techniques, identifie les risques et met à jour le planning.
5. Pour la soutenance finale, l’équipe prépare une présentation, une vidéo de deux minutes, un site web de documentation et un dépôt Git, conformément aux critères de validation.

### Tableau des fonctions et critères

| Fonction | Critère | Niveau attendu | Flexibilité |
|---|---|---|---|
| FP1 : préparer une boisson | Dosage des ingrédients de la recette choisie | Les 6 pompes distribuent les volumes prévus dans la recette ; dosage à calibrer par des essais | F0 |
| FP2 : suivre les boissons utilisées | Quantité consommée par boisson | Enregistrer les mL distribués par chaque pompe, sans capteur de niveau dans les bouteilles | F0 |
| FP3 : prévenir l’utilisateur | Alerte de niveau bas | Alerter sur l’application avant l’épuisement estimé d’une boisson ; seuil à définir | F1 |
| FP4 : identifier l’utilisateur | Lecture de la carte RFID | Reconnaître une carte RFID autorisée | F1 |
| FP5 : sélectionner une recette | Recettes disponibles dans l’automate | Plusieurs recettes sélectionnables depuis l’IHM | F0 |
| FP6 : créer une recette | Création depuis l’IHM | Créer une recette à partir des liquides disponibles | F1 |
| FP7 : garantir le dosage | Précision du dosage | Précision à définir et à vérifier par des essais | F0 |
| FC1 : déplacer le verre | Plateau rotatif et convoyeur | 1 moteur pour le plateau rotatif et 1 ou 2 moteurs pour le convoyeur | F1 |
| FC2 : détecter le verre | Présence et position du verre | Aucun versement si le verre est absent ou mal positionné | F0 |
| FC3 : commander la porte | Ouverture et fermeture | La porte est commandée par un servomoteur et un mécanisme de piston | F0 |
| FC4 : commander la machine | Pilotage des actionneurs | Un automate commande les pompes, les moteurs et la porte | F0 |
| FC5 : informer l’utilisateur | Signalisation lumineuse | Les LEDs indiquent l’état de la machine | F1 |
| FC6 : communiquer avec l’application | Échange de données | Communication entre la machine et l’application ; matériel à définir | F1 |
| FC7 : adapter l’apparence de la machine | Personnalisation esthétique | Conception adaptable à l’esthétique du bar | F1 |
| FC8 : simuler le système | Jumeau numérique NX MCD | Tester le système complet et afficher son état de fonctionnement | F1 |