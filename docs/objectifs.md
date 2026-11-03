---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

L’objectif est de concevoir et de réaliser en groupe une machine fonctionnelle qui respecte les besoins et les critères définis par le professeur. Ce projet mobilise plusieurs domaines, notamment la conception, l’automatisme et la programmation. La machine devra préparer des boissons en distribuant les quantités prévues pour chaque recette.

## Contexte

Ce projet pédagogique est réalisé par le groupe 6.2 dans le cadre de la formation d’ingénieur à UniLaSalle Amiens, pour l’année 2026-2027. Il porte sur la conception d’un système de dosage de liquides et s’inscrit dans un travail de plus de 100 heures réparties sur deux semestres.

Le groupe souhaite faciliter la préparation de boissons composées de plusieurs liquides, en proposant une machine capable de distribuer les quantités prévues pour chaque recette.

## Problème et public cible

La préparation d’une boisson composée de plusieurs liquides demande de mesurer et de verser chaque ingrédient. Cette opération peut prendre du temps et rendre les quantités moins régulières d’une préparation à l’autre.

Le projet s’adresse aux personnes qui utiliseront la machine, notamment les étudiants et les utilisateurs autorisés. Le besoin est de leur permettre de choisir une boisson et d’obtenir une préparation réalisée selon une recette et une quantité définies. L’utilisateur doit également pouvoir savoir si les boissons nécessaires à sa préparation sont encore disponibles.

## Cahier des charges

1. Objectif
Concevoir une machine capable de préparer des cocktails en dosant automatiquement plusieurs boissons, puis de déplacer le verre à l’aide d’un plateau rotatif et d’un convoyeur.

2. Fonctionnement attendu
- L’utilisateur s’identifie avec une carte RFID et choisit un cocktail depuis l’application.
- La machine dose les boissons avec six pompes.
- Le système calcule le volume utilisé pour chaque cocktail et met à jour le stock estimé des bouteilles.
- L’application avertit l’utilisateur lorsqu’une boisson approche de l’épuisement. Cette estimation repose sur les doses distribuées, sans capteur de niveau dans les bouteilles.
- Un capteur détecte le passage du verre à la fin du convoyeur.
- Un servomoteur commande l’ouverture et la fermeture de la porte grâce à un mécanisme de piston.
- Des LEDs indiquent l’état de la machine.

3. Commande et matériel envisagés
- 6 pompes pour distribuer les boissons.
- 2 ou 3 moteurs : un pour le plateau rotatif et un ou deux pour le convoyeur.
- 1 capteur pour détecter le verre en fin de convoyeur.
- 1 servomoteur pour la porte.
- Des LEDs de signalisation.
- 1 lecteur RFID et 1 carte RFID.
- Un automate pour commander les pompes, les moteurs et la porte.
- Pour la communication avec l’application : 2 ESP32 C3 ou 1 Raspberry Pi. Ce choix reste à définir.

4. Réglage et essais
Le nombre de tours de chaque pompe devra être déterminé par des essais pour obtenir le bon volume en millilitres pour chaque boisson. Les mesures permettront aussi de vérifier la précision du dosage et de fiabiliser le suivi des quantités restantes dans les bouteilles.

Petite précision technique : la densité seule ne suffit pas à calculer le nombre de tours. Le plus simple est de calibrer chaque pompe en mesurant le volume réellement distribué lors des essais.

| Fonction | Critère | Niveau attendu | Flexibilité |
|---|---|---|---|
| FP1 : préparer une boisson | Dosage des ingrédients de la recette choisie | Les 6 pompes distribuent les volumes prévus dans la recette ; dosage à calibrer par des essais | F0 |
| FP2 : suivre les boissons utilisées | Quantité consommée par boisson | Enregistrer les mL distribués par chaque pompe, sans capteur de niveau dans les bouteilles | F0 |
| FP3 : prévenir l’utilisateur | Alerte de niveau bas | Alerter sur l’application avant l’épuisement estimé d’une boisson ; seuil à définir | F1 |
| FP4 : identifier l’utilisateur | Lecture de la carte RFID | Reconnaître une carte RFID autorisée | F1 |
| FC1 : déplacer le verre | Plateau et convoyeur | 1 moteur pour le plateau rotatif et 1 ou 2 moteurs pour le convoyeur | F1 |
| FC2 : détecter le verre | Détection en fin de convoyeur | Détecter le passage du verre à l’aide d’un capteur | F0 |
| FC3 : commander la porte | Ouverture et fermeture | Déplacer la porte avec un servomoteur et un mécanisme de piston ; ouverture lorsque le cycle est terminé | F0 |
| FC4 : commander la machine | Pilotage des actionneurs | Un automate commande les pompes, les moteurs et la porte | F0 |
| FC5 : informer l’utilisateur | Signalisation lumineuse | Les LEDs indiquent l’état de la machine | F1 |
| FC6 : communiquer avec l’application | Choix du matériel de communication | 2 ESP32 C3 ou 1 Raspberry Pi ; choix à définir | F2 |
