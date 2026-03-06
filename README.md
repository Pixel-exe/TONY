# TONY – Assistant IA Vocal avec Interface Futuriste

TONY est un assistant IA expérimental que j'ai développé pour explorer l'intégration entre **interface graphique moderne, intelligence artificielle temps réel et interaction vocale**.

Le projet s'inspire des assistants de science-fiction et vise à créer une **interface immersive capable de contrôler différentes applications via la voix**.

Ce projet a été réalisé dans un objectif **d'apprentissage et de portfolio**, afin de travailler sur :

- les interfaces React
- les API d'intelligence artificielle
- la communication temps réel
- l'architecture modulaire d'applications

---

# Aperçu du projet

TONY est une interface qui permet :

- d'interagir avec une IA **par la voix ou par texte**
- de **contrôler différentes fonctions et applications**
- d'afficher une **interface futuriste animée**
- de tester des interactions homme-machine avancées

Le projet est pensé pour évoluer vers un **assistant personnel complet**.

---

# Technologies utilisées

- **React**
- **JavaScript**
- **WebRTC**
- **OpenAI Realtime API**
- **CSS / animations**
- **LocalStorage (gestion des paramètres)**

---

# Fonctionnalités principales

## Assistant vocal temps réel

TONY peut communiquer avec l'utilisateur grâce à une connexion audio bidirectionnelle :

- activation du microphone
- transmission audio en temps réel
- génération de réponses vocales
- génération de réponses textuelles

La communication est gérée via **WebRTC** et un **DataChannel** pour les événements.

---

## Système de fonctions contrôlées par l'IA

TONY peut appeler des fonctions programmées dans l'application.

Exemples possibles :

- ouvrir une application
- récupérer des informations système
- envoyer des notifications
- effectuer des recherches
- contrôler certains éléments de l'interface

Les fonctions disponibles sont envoyées dynamiquement à l'IA lors de la création de la session.

---

## Interface graphique futuriste

L'interface est conçue pour ressembler à un système holographique :

- thème bleu lumineux
- animations interactives
- visualiseur audio réactif
- panneaux d'applications
- transitions animées

L'objectif est de créer une **expérience immersive proche d'un assistant de science-fiction**.

---

## Système d'applications

TONY fonctionne comme un **hub d'applications**.

Chaque application :

- est un composant React indépendant
- peut être ouverte ou fermée depuis l'interface
- suit une structure standard pour l'intégration dans le système

Cela permet d'ajouter facilement de nouvelles fonctionnalités.

---

## Paramètres utilisateur

Les paramètres du système sont sauvegardés localement.

Ils permettent notamment de modifier :

- le modèle IA utilisé
- la voix de l'assistant
- le prompt système
- certaines options d'interface

Les paramètres sont stockés dans le **localStorage du navigateur**.

---

# Structure simplifiée du projet
