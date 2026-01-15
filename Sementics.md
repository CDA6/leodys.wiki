# Sémantiques Flutter & Contrôle Vocal

Ce document explique le fonctionnement du système de **Semantics** de Flutter, essentiel pour :
- l’**accessibilité** (TalkBack, VoiceOver)
- le **contrôle vocal** (Voice Access, Voice Control)

---

## 1. Le concept : Pourquoi les sémantiques ?

Contrairement aux applications natives (iOS / Android) qui utilisent des composants système accessibles par défaut, **Flutter dessine chaque pixel à l’écran**.

➡️ Un lecteur d’écran ou un assistant vocal **ne peut pas deviner** qu’un rectangle bleu est un bouton ou lire un texte dessiné, **sans description explicite**.

### L’arbre sémantique (Semantics Tree)

Il agit comme un **pont** :

- **Côté Flutter** : interface visuelle
- **Côté OS** : représentation textuelle et fonctionnelle (boutons, sliders, listes)

C’est cet arbre que l’OS utilise pour :
- lire l’interface
- déclencher des actions vocales

---

## 2. Exemple concret : Application "Maison Intelligente"

Copiez ce code dans votre fichier `main.dart` pour tester.

```dart
import 'package:flutter/material.dart';
import 'package:flutter/rendering.dart';

void main() {
  runApp(const MonAppSemantique());
}

class MonAppSemantique extends StatelessWidget {
  const MonAppSemantique({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Démo Sémantique',
      // showSemanticsDebugger: true, // Décommentez pour visualiser l’arbre sémantique
      theme: ThemeData(
        primarySwatch: Colors.blue,
        useMaterial3: true,
      ),
      home: const PageControleVocal(),
    );
  }
}

class PageControleVocal extends StatefulWidget {
  const PageControleVocal({super.key});

  @override
  State<PageControleVocal> createState() => _PageControleVocalState();
}

class _PageControleVocalState extends State<PageControleVocal> {
  bool _lumiereSalon = false;
  double _temperature = 20.0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Contrôle Maison"),
        leading: ExcludeSemantics(
          child: Icon(Icons.home),
        ),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.all(20.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              
              // --- CAS 1 : Regroupement ---
              MergeSemantics(
                child: Row(
                  children: [
                    const Icon(Icons.thermostat, size: 40, color: Colors.orange),
                    const SizedBox(width: 10),
                    Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: const [
                        Text("Thermostat Salon", style: TextStyle(fontWeight: FontWeight.bold)),
                        Text("État : Connecté", style: TextStyle(color: Colors.grey)),
                      ],
                    ),
                  ],
                ),
              ),

              const Divider(height: 30),

              // --- CAS 2 : Bouton vocal ---
              Semantics(
                button: true,
                enabled: true,
                label: "Lumière du salon",
                toggled: _lumiereSalon,
                hint: "Double taper pour changer",
                onTap: () {
                  setState(() => _lumiereSalon = !_lumiereSalon);
                },
                child: GestureDetector(
                  onTap: () => setState(() => _lumiereSalon = !_lumiereSalon),
                  child: Container(
                    padding: const EdgeInsets.all(20),
                    decoration: BoxDecoration(
                      color: _lumiereSalon ? Colors.yellow[100] : Colors.grey[200],
                      borderRadius: BorderRadius.circular(15),
                      border: Border.all(color: _lumiereSalon ? Colors.orange : Colors.grey),
                    ),
                    child: Row(
                      mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      children: [
                        const Text("Lumière Salon", style: TextStyle(fontWeight: FontWeight.bold)),
                        Icon(_lumiereSalon ? Icons.lightbulb : Icons.lightbulb_outline),
                      ],
                    ),
                  ),
                ),
              ),

              const Divider(height: 30),

              // --- CAS 3 : Slider contrôlable à la voix ---
              Semantics(
                slider: true,
                label: "Réglage Température",
                value: "${_temperature.round()} degrés",
                onIncrease: () {
                  setState(() => _temperature = (_temperature + 1).clamp(15.0, 30.0));
                },
                onDecrease: () {
                  setState(() => _temperature = (_temperature - 1).clamp(15.0, 30.0));
                },
                child: Column(
                  children: [
                    Text("Température cible : ${_temperature.round()}°C"),
                    Slider(
                      value: _temperature,
                      min: 15,
                      max: 30,
                      divisions: 15,
                      label: _temperature.round().toString(),
                      onChanged: (val) => setState(() => _temperature = val),
                    ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## 3. Analyse détaillée : contrôle vocal

### A. Widget `Semantics`

Ajoute des métadonnées invisibles.

- `label` : nom utilisé par la commande vocale
- `button: true` : élément interactif
- `onTap` : action déclenchée par la voix ou TalkBack

📢 **Commande vocale possible** :
> « Cliquer sur Lumière du salon »

---

### B. Gestion d’état (`toggled`)

```dart
toggled: _lumiereSalon
```

Résultat vocal :
> « Lumière du salon, interrupteur, activé »

L’utilisateur connaît l’état **sans interaction**.

---

### C. Actions abstraites (`onIncrease / onDecrease`)

```dart
onIncrease: () {}
onDecrease: () {}
```

📢 Commandes possibles :
- « Augmenter Réglage Température »
- « Diminuer Réglage Température »

🎯 Avantage : évite de manipuler un slider à la voix.

---

### D. Regroupement (`MergeSemantics`)

Sans regroupement :
> Icône… pause… Texte… pause… État…

Avec `MergeSemantics` :
> « Thermostat Salon, État connecté »

✔️ Lecture fluide et naturelle.

---

### E. Exclusion (`ExcludeSemantics`)

Utilisé pour les éléments décoratifs.

🎯 Objectif :
- réduire le bruit auditif
- accélérer la navigation

---

## 4. Comment tester ?

### Visuellement

Décommentez :

```dart
showSemanticsDebugger: true,
```

Affiche ce que le système **voit réellement**.

---

### Sur appareil réel

#### Android
- TalkBack (accessibilité)
- Voice Access (contrôle vocal)

#### iOS
- VoiceOver
- Contrôle Vocal

🎤 Essayez :
> « Cliquer sur Lumière du salon »

✨ Et observez la magie.

---

## Conclusion

Les sémantiques Flutter sont :
- indispensables pour l’accessibilité
- cruciales pour le contrôle vocal
- un marqueur de **qualité professionnelle**

Une app accessible est **meilleure pour tous**.

