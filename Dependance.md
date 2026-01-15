# Documentation des Dépendances du Projet

Ce document répertorie les bibliothèques utilisées dans le fichier `pubspec.yaml` et décrit leur fonction principale au sein de l'application.

## Interface Utilisateur (UI) & Affichage

- **cupertino_icons (^1.0.8)** : Fournit l'ensemble des icônes par défaut du style iOS (Apple) pour l'application.
- **flutter_map (^8.2.2)** : Une implémentation de carte polyvalente (souvent utilisée avec OpenStreetMap) alternative à Google Maps.
- **latlong2 (^0.9.1)** : Bibliothèque légère pour gérer les coordonnées géographiques (latitude/longitude), généralement utilisée de pair avec `flutter_map`.
- **flutter_pdfview (^1.4.3)** : Permet d'afficher des documents PDF directement à l'intérieur de l'application (visionneuse native).
- **syncfusion_flutter_datagrid (^32.1.22)** : Composant avancé pour afficher des données sous forme de tableaux ou de grilles (DataGrid) avec fonctionnalités de tri et filtrage.

## Fonctionnalités Système & Matériel

- **url_launcher (^6.3.2)** : Permet d'ouvrir des URL externes, de lancer des appels téléphoniques, d'envoyer des SMS ou des emails depuis l'application.
- **internet_connection_checker (^3.0.1)** : Vérifie si l'appareil dispose d'une connexion internet active (utile pour gérer le mode hors ligne).
- **image_picker (^1.2.1)** : Permet à l'utilisateur de sélectionner des images depuis la galerie ou de prendre une photo avec la caméra.
- **cunning_document_scanner (^1.4.0)** : Utilise la caméra pour scanner des documents physiques (détection des bords, recadrage).
- **mobile_scanner (^7.1.4)** : Scanner performant pour lire les QR codes et les codes-barres via la caméra.
- **geolocator (^14.0.2)** : Fournit l'accès aux services de localisation (GPS) de l'appareil.
- **local_auth (^2.3.0)** : Gère l'authentification biométrique locale (Face ID, Touch ID / empreintes digitales).

## Gestion des Données & Stockage

- **supabase_flutter (^2.12.0)** : Intégration officielle pour Supabase (alternative open-source à Firebase) pour l'authentification, la base de données et le stockage.
- **shared_preferences (^2.5.4)** : Stockage simple et persistant de données clés-valeurs (utile pour sauvegarder des paramètres utilisateur simples).
- **hive (^2.2.3)** : Base de données NoSQL locale très rapide et légère, écrite en Dart pur.
- **hive_flutter (^1.1.0)** : Extension de Hive facilitant son intégration spécifique avec Flutter.
- **path_provider (^2.1.5)** : Permet de trouver les chemins d'accès corrects vers les dossiers de documents ou de cache sur iOS et Android.

## Utilitaires & Outils

- **logger (^2.6.2)** : Outil pour afficher des logs (journaux) formatés et lisibles dans la console de débogage.
- **pdf (^3.11.3)** : Bibliothèque pour créer et générer des fichiers PDF par programmation.
- **share_plus (^12.0.1)** : Plugin pour partager du contenu (texte, fichiers, liens) via les boîtes de dialogue de partage natives du système.
- **provider (^6.1.5+1)** : Solution populaire et recommandée pour la gestion d'état (State Management) et l'injection de dépendances.
