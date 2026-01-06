# **📏 Conventions de Nommage & Architecture**

"Un code propre est un code qui se lit comme de la prose."

Ce document liste les règles strictes à respecter sur le projet **\[Nom de l'App\]** pour garantir la maintenabilité et la lisibilité du code.

## **1\. Règles de Nommage (Casse)**

En Dart et Flutter, nous respectons scrupuleusement les recommandations officielles de [Effective Dart](https://dart.dev/guides/language/effective-dart/style).

| Élément | Format | Exemple Correct | ❌ À ne pas faire |
| :---- | :---- | :---- | :---- |
| **Fichiers & Dossiers** | snake\_case | user\_profile.dart auth\_repository.dart | UserProfile.dart authRepository.dart |
| **Classes, Enums, Typedefs** | PascalCase | class UserProfile {} enum UserStatus {} | class userProfile {} class user\_profile {} |
| **Variables, Fonctions** | camelCase | String userName; void getUserData() {} | String UserName; void get\_user\_data() {} |
| **Constantes** | camelCase | const defaultTimeout \= 300; | const DEFAULT\_TIMEOUT \= 300; *(Style Java)* |
| **Extensions de fichiers** | snake\_case | assets/images/logo\_white.png | assets/images/LogoWhite.png |

## **2\. Sémantique & Suffixes**

Le nom d'un fichier ou d'une classe doit indiquer **ce qu'il est** (sa nature technique) et **ce qu'il fait** (son domaine fonctionnel).

### **2.1 Les Widgets (UI)**

* **Écrans (Pages entières) :** Doivent finir par Screen ou Page.  
  * ✅ LoginScreen (login\_screen.dart)  
  * ✅ SettingsPage (settings\_page.dart)  
* **Composants réutilisables :** Doivent être explicites.  
  * ✅ PrimaryButton, UserAvatar, CustomTextField

### **2.2 La Logique (Business Logic)**

* **Modèles de données :** Suffixe Model ou Entity (si Clean Architecture).  
  * ✅ UserModel (user\_model.dart)  
* **Gestion d'état :** Suffixe selon le state management utilisé (Provider/Riverpod/Bloc).  
  * ✅ AuthNotifier (Riverpod), AuthBloc, CartController  
* **Services / Data :**  
  * ✅ AuthRepository (interface avec la donnée)  
  * ✅ ApiService (appels HTTP bruts)

## **3\. Architecture des Dossiers**

La structure du projet dans lib/ doit suivre cette organisation :

lib/  
├── config/              \# Routes, Thèmes, Constantes globales  
│   ├── theme.dart  
│   └── routes.dart  
├── data/                \# Couche Data (API, Modèles JSON)  
│   ├── models/          \# ex: user\_model.dart  
│   ├── repositories/    \# ex: auth\_repository.dart  
│   └── services/        \# ex: api\_client.dart (Dio/Http)  
├── logic/               \# Gestion d'état (Providers/Blocs)  
│   └── auth/            \# ex: auth\_notifier.dart  
├── ui/                  \# Tout ce qui est visuel  
│   ├── screens/         \# Les pages complètes  
│   │   ├── home/  
│   │   └── login/  
│   └── widgets/         \# Les petits composants réutilisables (Boutons, Cards...)  
└── utils/               \# Fonctions utilitaires (Dates, Formatteurs)  
    └── date\_formatter.dart

## **4\. Bonnes Pratiques Flutter**

### **4.1 Imports**

Préférez les imports relatifs pour les fichiers proches, et absolus (package:) pour les fichiers distants, mais soyez consistants.  
Le linter est configuré pour forcer un style.

### **4.2 Variables Privées**

Utilisez l'underscore \_ pour rendre une variable ou une méthode privée à son fichier.

// Privé (accessible uniquement dans ce fichier)  
String \_apiKey \= "12345";

// Public (accessible depuis les autres fichiers)  
String appVersion \= "1.0.0";

### **4.3 Widgets Const**

Ajoutez le mot-clé const partout où c'est possible. Cela améliore considérablement les performances de l'application en évitant des reconstructions inutiles.

// ✅ Bien  
const SizedBox(height: 20),

// ❌ Moins bien (si la taille ne change jamais)  
SizedBox(height: 20),

## **5\. Qualité du Code (Linting)**

Le projet utilise le package flutter\_lints.  
⛔️ Interdiction de merger une Pull Request si le linter affiche des warnings.  
Pour vérifier votre code avant un commit :

flutter analyze  
