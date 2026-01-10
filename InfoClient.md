# Application d’Accompagnement pour les Utilisateurs en Situation de Handicap

## Vue d’ensemble

Application multi-plateforme (Mobile, Web, Bureau) destinée à accompagner les personnes en situation de handicap cognitif, notamment la dyslexie, la dyscalculie et troubles associés. Elle repose sur l’accessibilité, la synthèse vocale, la reconnaissance vocale, l’OCR et l’intelligence artificielle afin de renforcer l’autonomie et l’inclusion.

---

## Architecture technique

### Plateforme principale

**Supabase** :
- Stockage sécurisé des fichiers et médias
- Base de données centralisée
- Authentification et sécurisation des accès

### Synchronisation locale

**Hive** :
- Cache des données utilisateur
- Cartes d’abonnement
- Informations de paiement

---

## Principes généraux

- Aucun paramétrage utilisateur des modèles IA/OCR
- Synthèse vocale omniprésente avec bouton microphone toujours accessible
- Désactivation automatique des fonctionnalités réseau en cas de perte de connexion
- Compatibilité multi-plateforme avec justification des compromis techniques

---

## Accessibilité

### Thème dyslexie

- Palette de couleurs adaptée (noir/jaune ou alternatives)
- Espacement optimisé et police adaptée
- Polices spécifiques dyslexie
- Contrastes élevés pour troubles visuels

---

## Fonctionnalités prioritaires – Phase 1

### 1. Authentification par empreinte digitale

- Authentification biométrique native
- Alternative PIN en cas d’échec ou d’incompatibilité

### 2. Profil utilisateur personnalisé

- Nom et prénom
- Téléphone
- Email
- Avatar / photo de profil

### 3. Lecteur audio par synthèse vocale pour textes scannés

- Lecture vocale de documents scannés
- Mémorisation de la position de lecture
- Pause / reprise
- Support multi-langues
- Paramètres adaptés dyslexie

### 4. Calculatrice visuelle pour la dyscalculie

- Interface graphique intuitive
- Opérations de base
- Lecture vocale des résultats
- Historique des calculs

### 5. Stockage crypté de fichiers confidentiels

- Documents officiels (CI, permis, assurance…)
- Chiffrement local et cloud
- Synchronisation sécurisée

### 6. Bloc-notes avec Speech-to-Text et Text-to-Speech

- Saisie manuelle ou vocale
- Conversion automatique en texte
- Lecture vocale
- Sauvegarde automatique

### 7. Saisie des cartes d’abonnement par photo

- Photo recto / verso
- OCR du code-barres
- Stockage local + cloud
- Affichage type carte

### 8. Cartographie et itinéraires

- Géolocalisation automatique ou manuelle
- Itinéraires à pied
- Navigation guidée

### 9. Système de notifications pour référents

- Référent handicap
- Référent CAP Emploi
- Référent AGEFIPH
- Notifications par email
- Synthèse vocale

### 10. Lecteur OCR universel

- Texte imprimé et manuscrit
- Mode hors ligne (Tesseract)
- Mode en ligne avancé

### 11. OCR pour tickets de caisse

- Scan du ticket
- Détection du montant
- Historique des dépenses
- Lecture vocale

### 12. Lecture vocale de l’heure

- Bouton dédié
- Format 12h / 24h

### 13. Module orientation droite / gauche

- Utilisation caméra
- Détection temps réel
- Retour vocal
- Mobile prioritaire

### 14. Reconnaissance de véhicule par immatriculation

- Photo de la plaque
- Identification modèle et type
- Lecture vocale

### 15. OCR pour cartes à jouer

- Reconnaissance carte traditionnelle
- Synthèse vocale
- Mobile uniquement

---

## Fonctionnalités secondaires – Phase 2

### 1. Reformulation de texte par IA

- Résumé automatique
- Lecture vocale
- Entrées texte, PDF, Markdown

### 2. Chat vocal avec IA

- Dialogue vocal
- Réponses audio
- Historique conservé

### 3. Reconnaissance de formes domestiques

- 80 objets du quotidien
- Caméra temps réel
- Retour vocal

### 4. Podcasts personnalisés

- France Culture
- France Inter
- Ajout utilisateur

### 5. Lecteur vocal de sites institutionnels

- service-public.gouv.fr
- agefiph.fr
- handicap.gouv.fr

### 6. Agenda intégré

- Synchronisation Google Agenda
- Ajout / modification / suppression

### 7. Alarmes vocales

- Annonces vocales
- Support mobile et desktop

### 8. Gestion des dépenses

- Entrée manuelle ou vocale
- Google Pay
- Aide au rendu de monnaie

### 9. Forum communautaire

- Partage d’expériences
- Thématiques handicap
- Modération

---

## Plateforme et déploiement

- Mobile (iOS / Android) : support complet
- Bureau (Windows / macOS / Linux) : support adapté
- Web : fonctionnalités sans dépendance matériel

---

## Notes importantes pour le développement

- Accessibilité-first
- Données sensibles chiffrées
- Mode hors ligne prioritaire
- Taille de police configurable
- Thèmes clair / sombre / dyslexie
- Utilisation possible sans compte

