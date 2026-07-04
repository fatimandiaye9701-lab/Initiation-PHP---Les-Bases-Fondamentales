# PROJET FINAL NOTÉ — SYSTÈME DE GESTION DE CONTACTS
## Jour 4 Après-midi — Durée : 2h30 | Noté /20

---

## Objectif

Créer une application web complète de gestion de contacts avec authentification, CRUD, upload de photo, et recherche.

---

## Fonctionnalités attendues

1. **Authentification** : inscription, connexion, déconnexion
2. **CRUD Contacts** : ajouter, lister, modifier, supprimer
3. **Champs par contact** : nom, prénom, téléphone, email, adresse, photo
4. **Upload photo** : validation type/taille, redimensionnement
5. **Recherche** : par nom ou prénom
6. **Interface** : HTML/CSS propre et responsive

---

## Structure des fichiers

```
gestion-contacts/
├── config.php          (connexion BDD)
├── index.php           (liste des contacts + recherche)
├── login.php           (connexion)
├── register.php        (inscription)
├── logout.php          (déconnexion)
├── ajouter.php         (formulaire d'ajout)
├── modifier.php        (formulaire de modification)
├── supprimer.php       (suppression)
├── uploads/            (dossier photos)
└── style.css           (feuille de style)
```

---

## Base de données

```sql
CREATE DATABASE gestion_contacts CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE gestion_contacts;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    mot_de_passe VARCHAR(255) NOT NULL,
    date_creation DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE contacts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    nom VARCHAR(100) NOT NULL,
    prenom VARCHAR(100) NOT NULL,
    telephone VARCHAR(20),
    email VARCHAR(255),
    adresse TEXT,
    photo VARCHAR(255),
    date_creation DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

---

## Grille de notation (/20)

| Critère | Points |
|:---|:---:|
| **Authentification** (inscription, connexion, déconnexion, sessions) | 3 |
| **CRUD complet** (lister, ajouter, modifier, supprimer) | 5 |
| **Upload photo** (validation type, taille, déplacement) | 3 |
| **Recherche** (par nom/prénom) | 1 |
| **Sécurité** (requêtes préparées PDO, htmlspecialchars, validation) | 4 |
| **Interface et UX** (HTML/CSS propre, responsive) | 2 |
| **Code propre et commenté** | 2 |
| **TOTAL** | **/20** |

---

## Livrables

1. Dossier zippé contenant tous les fichiers PHP
2. Fichier SQL d'export de la base de données
3. Capture d'écran de l'application en fonctionnement

---

**Bonne chance à tous !** 🚀
