# Spécification Technique des Données
## Messagerie Offline-First

Ce document définit les **modèles de données**, les **schémas de base de données** (Local & Serveur) et la **stratégie de synchronisation** pour les entités **Message** et **Referent**.

---

## 1. Stratégie de Synchronisation

Pour assurer la compatibilité entre l'application locale (**SQLite**) et le serveur (**PostgreSQL**), les règles suivantes s'appliquent :

- **Identifiants (ID)**  
  Utilisation stricte d'UUID v4 générés par l'application mobile à la création.  
  ❌ Pas d'auto‑incrément.

- **Format de Date**
  - Dart : `DateTime`
  - Transport (JSON) : ISO‑8601 UTC  
    Exemple : `2023-10-27T14:00:00.000Z`
  - SQLite : `TEXT`
  - PostgreSQL : `TIMESTAMP WITH TIME ZONE`

- **Suppression (Soft Delete)**  
  Utilisation du champ `deletedAt`.  
  Une ligne n'est jamais physiquement supprimée tant que la synchronisation n'est pas purgée.

- **Versionnage**  
  Le champ `updatedAt` est utilisé pour :
  - la résolution de conflits (*Last Write Wins*)
  - la récupération différentielle (*delta sync*)

---

## 2. Modèles de Données (Dart)

Les classes Dart incluent les champs techniques nécessaires à la synchronisation.

### 2.1 Entité : Referent

```dart
class Referent {
  final String id;
  final String name;
  final String email;
  final String role;
  final String category;

  // Champs techniques pour la synchro
  final DateTime updatedAt;
  final DateTime? deletedAt; // Null si actif, date si supprimé

  const Referent({
    required this.id,
    required this.name,
    required this.email,
    required this.role,
    required this.category,
    required this.updatedAt,
    this.deletedAt,
  });
}
```

### 2.2 Entité : MessageEntity

```dart
class MessageEntity {
  final String id;
  final String referentId;
  final String referentName; // Dénormalisation pour affichage offline rapide
  final String subject;
  final String body;
  final DateTime sentAt;

  // Champs techniques pour la synchro
  final DateTime updatedAt;
  final DateTime? deletedAt;

  const MessageEntity({
    required this.id,
    required this.referentId,
    required this.referentName,
    required this.subject,
    required this.body,
    required this.sentAt,
    required this.updatedAt,
    this.deletedAt,
  });
}
```

---

## 3. Schéma SQLite (Local / Mobile)

SQLite est typé dynamiquement. Les dates sont stockées en `TEXT` pour une compatibilité maximale avec Dart.

### Table : Referents

```sql
CREATE TABLE Referents (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  role TEXT NOT NULL,
  category TEXT NOT NULL,
  updated_at TEXT NOT NULL, -- Format ISO-8601
  deleted_at TEXT          -- NULL ou Format ISO-8601
);
```

### Table : Messages

```sql
CREATE TABLE Messages (
  id TEXT PRIMARY KEY,
  referent_id TEXT NOT NULL,
  referent_name TEXT NOT NULL,
  subject TEXT NOT NULL,
  body TEXT NOT NULL,
  sent_at TEXT NOT NULL,    -- Format ISO-8601
  updated_at TEXT NOT NULL, -- Format ISO-8601
  deleted_at TEXT,          -- NULL ou Format ISO-8601

  FOREIGN KEY (referent_id) REFERENCES Referents (id) ON DELETE CASCADE
);
```

### Index

```sql
CREATE INDEX idx_messages_sent_at ON Messages(sent_at DESC);
```

---

## 4. Schéma PostgreSQL (Serveur)

PostgreSQL utilise des types stricts pour garantir l'intégrité des données.

### Table : referents

```sql
CREATE TABLE referents (
  id VARCHAR(36) PRIMARY KEY, -- UUID sous forme de String
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  role VARCHAR(100) NOT NULL,
  category VARCHAR(100) NOT NULL,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP WITH TIME ZONE DEFAULT NULL
);
```

### Table : messages

```sql
CREATE TABLE messages (
  id VARCHAR(36) PRIMARY KEY,
  referent_id VARCHAR(36) NOT NULL,
  referent_name VARCHAR(255) NOT NULL,
  subject VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  sent_at TIMESTAMP WITH TIME ZONE NOT NULL,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP WITH TIME ZONE DEFAULT NULL,

  CONSTRAINT fk_message_referent
    FOREIGN KEY (referent_id)
    REFERENCES referents (id)
    ON DELETE CASCADE
);
```

### Index

```sql
CREATE INDEX idx_referents_updated_at ON referents(updated_at);
CREATE INDEX idx_messages_updated_at ON messages(updated_at);
CREATE INDEX idx_messages_referent_id ON messages(referent_id);
```

---

## 5. Tableau de Mapping des Types

| Type Dart (Flutter) | SQLite (Local)       | PostgreSQL (Serveur)          |
|--------------------|---------------------|--------------------------------|
| String (UUID)      | TEXT                | VARCHAR(36) / UUID            |
| String (court)     | TEXT                | VARCHAR(255)                  |
| String (long)      | TEXT                | TEXT                           |
| DateTime           | TEXT (ISO‑8601)     | TIMESTAMP WITH TIME ZONE      |
| bool               | INTEGER (0 ou 1)    | BOOLEAN                        |

---

## 6. Workflow de Synchronisation (Exemple)

### 1. Pull (Récupération)

- L'app envoie au serveur la date de dernière synchronisation (`last_sync_date`)
- Le serveur exécute :

```sql
SELECT * FROM messages WHERE updated_at > last_sync_date;
```

- Le serveur renvoie :
  - les nouveaux messages
  - les messages modifiés
  - les messages supprimés (`deleted_at IS NOT NULL`)

- L'application met à jour sa base SQLite locale

### 2. Push (Envoi)

- L'app sélectionne les données créées ou modifiées localement
  - via un flag local (`is_dirty`)
  - ou via comparaison des dates
- L'app envoie les objets JSON
- Le serveur :
  - `INSERT` si l'entité n'existe pas
  - `UPDATE` si elle existe déjà

---

*Document converti en Markdown à partir de la spécification fournie.*

