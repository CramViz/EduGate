# Système de contrôle d'accès intelligent par QR Code

## Présentation du projet

Ce projet, réalisé à titre d'initiative personnelle pour un établissement scolaire, consiste à développer une solution numérique de contrôle et de gestion des accès des élèves par QR Code.

L'application permet de vérifier automatiquement l'autorisation d'accès d'un élève en fonction de son identité, de son inscription sur la liste des élèves autorisés et du créneau horaire en cours.

Cette solution vise à moderniser le contrôle des entrées, à renforcer la sécurité de l'établissement et à simplifier le travail du personnel d'accueil.

## Fonctionnalités principales

- Identification des élèves par QR Code.
- Lecture et traitement des QR Codes.
- Vérification automatique des autorisations d'accès.
- Comparaison de l'heure actuelle avec les créneaux horaires autorisés.
- Vérification de la présence de l'élève sur la liste correspondant au créneau.
- Signalisation visuelle et sonore du résultat du contrôle.
- Gestion centralisée des élèves et des autorisations.
- Interfaces dédiées aux différents profils utilisateurs.

## Principe de fonctionnement

1. L'élève présente son QR Code à l'accueil de l'établissement.
2. Le système scanne le QR Code et identifie l'élève.
3. L'application récupère la date et l'heure actuelles.
4. Le système vérifie si l'élève figure sur la liste des personnes autorisées pour le créneau correspondant.
5. Le résultat de la vérification est immédiatement communiqué au personnel d'accueil :
   - 🟢 **Accès autorisé** : signal sonore et affichage vert permettant au personnel d'autoriser l'entrée.
   - 🔴 **Accès refusé** : signal sonore et affichage rouge indiquant que l'élève n'est pas autorisé à entrer.

## Profils utilisateurs

### Administrateur

- Gestion des comptes élèves.
- Gestion des listes d'accès.
- Configuration des créneaux horaires.
- Gestion des autorisations d'entrée.
- Administration générale de l'application.

### Personnel d'accueil

- Scan des QR Codes des élèves.
- Vérification instantanée des autorisations.
- Visualisation du résultat du contrôle d'accès.
- Autorisation ou refus de l'entrée selon le résultat affiché.

### Élève

- Accès à son espace personnel.
- Consultation et présentation de son QR Code individuel.

## Technologies et concepts utilisés

- Génération et lecture de QR Codes.
- Authentification et gestion des droits d'accès.
- Traitement automatisé des données.
- Vérification des contraintes temporelles.
- Gestion de bases de données.
- Développement d'interfaces multi-utilisateurs.
- Automatisation des processus de contrôle.

## Objectifs du projet

- Moderniser et digitaliser le contrôle d'accès à un établissement scolaire.
- Réduire le temps de vérification manuelle des autorisations.
- Renforcer la sécurité des entrées.
- Limiter les erreurs humaines lors des contrôles.
- Fluidifier le passage des élèves à l'accueil.
- Centraliser la gestion des autorisations d'accès.

## Contexte

Projet développé de manière autonome, en dehors du cadre des enseignements, afin de répondre à un besoin concret de l'établissement scolaire.

Cette initiative personnelle illustre la capacité à identifier une problématique opérationnelle, à concevoir une solution informatique adaptée et à développer une application répondant aux besoins de plusieurs catégories d'utilisateurs.
