# Documentation du Module IA

Ce module fournit les services de détection d'objets (Computer Vision) basés sur **YOLOv8**.  
Il est maintenu par l'équipe **Data Science**.

---

##  Structure

- **Common** (`lib/common/ai`) : Contient les contrats (interfaces) et les entités partagées.
- **Features** (`lib/features/.../data`) : Contient les implémentations spécifiques des modèles.

---

##  Service 1 : Reconnaissance de Cartes

Ce service permet d'identifier des **cartes à jouer** à partir d'une photo statique.

| Élément | Détail |
|--------|--------|
| **Classe** | `CardModelService` |
| **Modèle utilisé** | `assets/models/best.tflite` (Custom YOLOv8) |
| **Entrée** | `File` (Image issue de la galerie ou d'une capture photo) |
| **Sortie** | `List<DetectionResult>` (Label + Confiance + Bounding Box) |

###  Exemple d'utilisation (UI)

```dart
// 1. Instancier
final aiService = CardModelService();

// 2. Charger (Au démarrage de l'écran ou dans un Bloc)
await aiService.loadModel();

// 3. Prédire
try {
  File imageFile = File('...'); // Votre image
  final results = await aiService.predict(imageFile);
  
  for (var result in results) {
    print("Carte trouvée : ${result.label}");
  }
} catch (e) {
  print("Erreur : $e");
}

// 4. Nettoyer (Important !)
aiService.dispose();
```

---

##  Service 2 : Détection d'Objets (Domestique)

Ce service détecte **80 types d'objets du quotidien** (personnes, chaises, téléphones...) en **temps réel**.

| Élément | Détail |
|--------|--------|
| **Classe** | `DomesticModelService` |
| **Modèle utilisé** | `assets/models/yolov8n.tflite` (COCO Dataset) |
| **Entrée** | `CameraImage` (Flux direct du package `camera`) |
| **Sortie** | `List<DetectionResult>` |

###  Exemple d'utilisation (avec `CameraController`)

```dart
final objectService = DomesticModelService();
await objectService.loadModel();

// Dans le stream de la caméra
controller.startImageStream((CameraImage image) async {
  //  Ne pas attendre le résultat pour la frame suivante
  // afin d'éviter le lag (logique de drop frame recommandée)
    
  final results = await objectService.predict(image);
  
  // Mettre à jour l'UI ici
});
```

---

##  Notes Importantes!

###  Thread UI
L'inférence prend environ **100 ms**.  
Si l'interface se fige, utilisez `compute()` pour déporter le traitement dans un **Isolate**.

###  Coordonnées
Les `boundingBox` retournées sont dans un référentiel **640 × 640**.

Vous devez appliquer une règle de proportion pour afficher les cadres sur l'écran :

```
x_ecran = x_box * (largeur_ecran / 640)
```

###  Permissions
Ce module **ne gère pas** les permissions caméra/stockage.  
C'est la responsabilité de la couche UI.



