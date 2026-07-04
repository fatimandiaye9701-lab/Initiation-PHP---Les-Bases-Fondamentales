# TP7 — BLOG AVEC BASE DE DONNÉES MYSQL
## Jour 4 Matin — Durée : 1h30

**Objectif :** Connecter PHP à MySQL avec PDO et créer un CRUD d'articles.

---

## Étape 1 : Créer la base de données

```sql
CREATE DATABASE blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE blog;

CREATE TABLE articles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titre VARCHAR(255) NOT NULL,
    contenu TEXT NOT NULL,
    date_creation DATETIME DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO articles (titre, contenu) VALUES
('Premier article', 'Contenu du premier article de démonstration.'),
('Deuxième article', 'Contenu du deuxième article avec plus de texte.'),
('PHP et MySQL', 'Découvrez comment connecter PHP à MySQL avec PDO.');
```

---

## Fichier : config.php (connexion BDD)

```php
<?php
$host = 'localhost';
$dbname = 'blog';
$user = 'root';
$pass = '';

try {
    $pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=utf8", $user, $pass);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    die('Erreur de connexion : ' . $e->getMessage());
}
?>
```

---

## Fichier : index.php (liste des articles)

```php
<?php require_once 'config.php'; ?>
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Blog</title>
</head>
<body>
    <h1>📝 Blog</h1>
    <a href="ajouter.php">➕ Nouvel article</a>
    <hr>
    <?php
    $stmt = $pdo->query('SELECT * FROM articles ORDER BY date_creation DESC');
    $articles = $stmt->fetchAll();
    ?>
    <?php foreach ($articles as $article): ?>
        <div style="border:1px solid #ccc; padding:15px; margin:10px 0; border-radius:5px;">
            <h2><?php echo htmlspecialchars($article['titre']); ?></h2>
            <p><small><?php echo $article['date_creation']; ?></small></p>
            <p><?php echo nl2br(htmlspecialchars(substr($article['contenu'], 0, 200))); ?>...</p>
            <a href="article.php?id=<?php echo $article['id']; ?>">Lire la suite</a>
            <a href="modifier.php?id=<?php echo $article['id']; ?>">✏️ Modifier</a>
            <a href="supprimer.php?id=<?php echo $article['id']; ?>" onclick="return confirm('Supprimer ?')">🗑️ Supprimer</a>
        </div>
    <?php endforeach; ?>
</body>
</html>
```

---

## Fichier : ajouter.php

```php
<?php
require_once 'config.php';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $stmt = $pdo->prepare('INSERT INTO articles (titre, contenu) VALUES (:titre, :contenu)');
    $stmt->execute([
        'titre' => $_POST['titre'],
        'contenu' => $_POST['contenu']
    ]);
    header('Location: index.php');
    exit;
}
?>
<!DOCTYPE html>
<html lang="fr">
<head><meta charset="UTF-8"><title>Nouvel article</title></head>
<body>
    <h1>➕ Nouvel article</h1>
    <form method="POST">
        <input type="text" name="titre" placeholder="Titre" required style="width:100%; padding:10px;"><br><br>
        <textarea name="contenu" placeholder="Contenu" rows="10" required style="width:100%; padding:10px;"></textarea><br><br>
        <button type="submit">Publier</button>
        <a href="index.php">Annuler</a>
    </form>
</body>
</html>
```
