# Tutoriel : Connexion et Opérations de Base avec des Bases de Données en Python

Ce tutoriel vous guide pas à pas pour connecter Python à des bases de données comme SQLite (SQL légère), une base SQL distante (ex. MySQL ou PostgreSQL), et MongoDB (NoSQL). Il est conçu pour être simple, clair et exécutable directement dans un notebook Google Colab sans complications. Nous couvrons les opérations de base : connexion, création/insertion, lecture, mise à jour et suppression (CRUD).

**Prérequis :**
- Un compte Google pour Colab (gratuit).
- Aucune installation locale – tout se passe dans Colab.
- Connaissances de base en Python.

**Comment utiliser :**
1. Créez un nouveau notebook Colab.
2. Copiez-collez les sections Markdown et code dans des cellules.
3. Exécutez les cellules une par une (Maj + Entrée).
4. Pour MongoDB et SQL distant, des installations automatiques sont incluses.

**Astuce :** Si vous avez une base réelle, adaptez les credentials. Ici, nous utilisons des simulations pour Colab.

---

## Installation des Prérequis (Exécutez en premier !)

**Explication :** Cette cellule installe les bibliothèques nécessaires pour SQLite (built-in), MySQL/PostgreSQL, et MongoDB. Elle est optionnelle pour SQLite seul.

```python
# Pour MySQL : !pip install mysql-connector-python -qq > /dev/null
# Pour PostgreSQL : !pip install psycopg2-binary -qq > /dev/null
# Pour MongoDB : !pip install pymongo mongomock -qq > /dev/null

print("Installations prêtes !")
```

---

## Section 1 : Connexion à SQLite (Base SQL Locale et Légère)

**Explication :** SQLite est idéal pour débuter car elle ne nécessite pas de serveur. Elle crée un fichier local. Nous allons :
1. Importer le module.
2. Se connecter (crée la base si inexistante).
3. Créer une table.
4. Insérer des données.
5. Lire, mettre à jour et supprimer.
6. Fermer la connexion.

```python
import sqlite3

# Étape 1 : Connexion (crée 'exemple.db' si inexistant)
try:
    conn = sqlite3.connect("exemple.db")
    cur = conn.cursor()
    print("Connexion à SQLite réussie !")
except Exception as e:
    print("Erreur de connexion :", e)

# Étape 2 : Créer une table
try:
    cur.execute("""
    CREATE TABLE IF NOT EXISTS utilisateurs (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nom TEXT NOT NULL,
        age INTEGER NOT NULL
    );
    """)
    conn.commit()
    print("Table 'utilisateurs' créée.")
except Exception as e:
    print("Erreur de création de table :", e)

# Étape 3 : Insérer des données
users = [("Alice", 30), ("Bob", 25), ("Chloé", 35)]
try:
    cur.executemany("INSERT INTO utilisateurs (nom, age) VALUES (?, ?)", users)
    conn.commit()
    print("Données insérées :", users)
except Exception as e:
    print("Erreur d'insertion :", e)

# Étape 4 : Lire des données
try:
    cur.execute("SELECT * FROM utilisateurs")
    rows = cur.fetchall()
    print("Contenu de la table :")
    for row in rows:
        print(row)
except Exception as e:
    print("Erreur de lecture :", e)

# Étape 5 : Mettre à jour (ex. : augmenter l'âge de Bob)
try:
    cur.execute("UPDATE utilisateurs SET age = ? WHERE nom = ?", (26, "Bob"))
    conn.commit()
    print("Âge de Bob mis à jour.")
except Exception as e:
    print("Erreur de mise à jour :", e)

# Étape 6 : Supprimer (ex. : supprimer Chloé)
try:
    cur.execute("DELETE FROM utilisateurs WHERE nom = ?", ("Chloé",))
    conn.commit()
    print("Chloé supprimée.")
except Exception as e:
    print("Erreur de suppression :", e)

# Relire pour vérifier
cur.execute("SELECT * FROM utilisateurs")
print("Table après modifications :", cur.fetchall())

# Étape 7 : Fermer la connexion
conn.close()
print("Connexion fermée.")
```

**Tâche pour pratiquer :** Ajoutez une colonne 'email' à la table et insérez des emails pour les utilisateurs.

---

## Section 2 : Connexion à une Base SQL Distante (ex. MySQL ou PostgreSQL)

**Explication :** Pour une base distante, utilisez un driver spécifique. Ici, exemple avec MySQL (adaptez pour PostgreSQL). Remplacez les placeholders par vos infos réelles (host, user, etc.). Étapes similaires à SQLite.

### Exemple avec MySQL

```python
import mysql.connector

# Étape 1 : Connexion (remplacez par vos credentials)
try:
    conn = mysql.connector.connect(
        host="localhost",  # ou IP distante
        user="root",       # votre utilisateur
        password="password",  # votre mot de passe
        database="ma_base"    # nom de la base
    )
    cur = conn.cursor()
    print("Connexion à MySQL réussie !")
except Exception as e:
    print("Erreur de connexion :", e)

# Étapes 2-7 : Similaires à SQLite (création, insertion, lecture, update, delete, close)
# Exemple rapide : Créer et insérer
cur.execute("""
CREATE TABLE IF NOT EXISTS utilisateurs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(255) NOT NULL,
    age INT NOT NULL
);
""")
cur.execute("INSERT INTO utilisateurs (nom, age) VALUES (%s, %s)", ("Alice", 30))
conn.commit()
cur.execute("SELECT * FROM utilisateurs")
print("Données :", cur.fetchall())

conn.close()
```

### Adaptation pour PostgreSQL

Remplacez `mysql.connector` par `psycopg2` et ajustez la connexion :
```python
import psycopg2

conn = psycopg2.connect(
    host="localhost",
    database="ma_base",
    user="postgres",
    password="password"
)
# Reste identique
```

**Tâche pour pratiquer :** Créez une requête SELECT avec WHERE (ex. : age > 25).

---

## Section 3 : Connexion à MongoDB (Base NoSQL)

**Explication :** MongoDB stocke des documents JSON-like. Nous utilisons pymongo pour une connexion réelle, ou mongomock pour simuler dans Colab (sans serveur). Étapes :
1. Importer et connecter.
2. Sélectionner base/collection.
3. Insérer documents.
4. Lire, mettre à jour, supprimer.

```python
from pymongo import MongoClient
import mongomock  # Pour simulation en Colab

# Étape 1 : Connexion (mongomock pour simuler ; remplacez par MongoClient("mongodb://localhost:27017/") pour réel)
try:
    client = mongomock.MongoClient()  # Ou MongoClient("votre_url_mongo")
    print("Connexion à MongoDB réussie !")
except Exception as e:
    print("Erreur de connexion :", e)

# Étape 2 : Sélectionner base et collection
db = client["ma_base"]
collection = db["utilisateurs"]

# Étape 3 : Insérer des documents
try:
    collection.insert_one({"nom": "Alice", "age": 30})
    collection.insert_many([{"nom": "Bob", "age": 25}, {"nom": "Chloé", "age": 35}])
    print("Documents insérés.")
except Exception as e:
    print("Erreur d'insertion :", e)

# Étape 4 : Lire des documents
try:
    docs = collection.find()
    print("Contenu de la collection :")
    for doc in docs:
        print(doc)
except Exception as e:
    print("Erreur de lecture :", e)

# Étape 5 : Mettre à jour (ex. : âge de Bob à 26)
try:
    collection.update_one({"nom": "Bob"}, {"$set": {"age": 26}})
    print("Âge de Bob mis à jour.")
except Exception as e:
    print("Erreur de mise à jour :", e)

# Étape 6 : Supprimer (ex. : supprimer Chloé)
try:
    collection.delete_one({"nom": "Chloé"})
    print("Chloé supprimée.")
except Exception as e:
    print("Erreur de suppression :", e)

# Relire pour vérifier
print("Collection après modifications :", list(collection.find()))

# Étape 7 : Fermer (optionnel pour mock)
client.close()
print("Connexion fermée.")
```

**Tâche pour pratiquer :** Ajoutez un champ 'email' aux documents et mettez à jour un document existant.

---

## Conclusion

Vous avez appris à connecter Python à SQLite, SQL distant et MongoDB, avec des opérations CRUD basiques. Ce tutoriel est optimisé : 
- Gestion d'erreurs avec try/except.
- Simulations pour Colab (mongomock).
- Étapes numérotées et tâches pratiques.
- Tout executable sans serveur externe par défaut.

Adaptez aux bases réelles en remplaçant les placeholders. Pour plus, consultez les docs officielles de sqlite3, pymongo, etc. Bonne continuation !
