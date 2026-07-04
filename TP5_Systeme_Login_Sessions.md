# TP5 — SYSTÈME DE LOGIN AVEC SESSIONS
## Jour 3 Matin — Durée : 1h30

**Objectif :** Créer un système d'authentification simple avec sessions.

---

## Structure des fichiers

```
login-system/
├── index.php          (page d'accueil)
├── login.php          (formulaire de connexion)
├── logout.php         (déconnexion)
├── profil.php         (page protégée)
└── verifier.php       (traitement du login)
```

---

## Fichier : login.php

```php
<?php
session_start();
// Si déjà connecté, rediriger vers profil
if (isset($_SESSION['user'])) {
    header('Location: profil.php');
    exit;
}
?>
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Connexion</title>
</head>
<body>
    <h1>Connexion</h1>
    <?php if (isset($_GET['erreur'])): ?>
        <p style="color:red;">❌ Identifiants incorrects</p>
    <?php endif; ?>
    <form method="POST" action="verifier.php">
        <input type="email" name="email" placeholder="Email" required><br><br>
        <input type="password" name="motdepasse" placeholder="Mot de passe" required><br><br>
        <button type="submit">Se connecter</button>
    </form>
</body>
</html>
```

---

## Fichier : verifier.php

```php
<?php
session_start();

// Base d'utilisateurs simulée
$utilisateurs = [
    'admin@email.com' => ['nom' => 'Admin', 'motdepasse' => '123456'],
    'jean@email.com' => ['nom' => 'Jean Dupont', 'motdepasse' => 'secret'],
];

$email = $_POST['email'] ?? '';
$motdepasse = $_POST['motdepasse'] ?? '';

if (isset($utilisateurs[$email]) && $utilisateurs[$email]['motdepasse'] === $motdepasse) {
    $_SESSION['user'] = [
        'email' => $email,
        'nom' => $utilisateurs[$email]['nom']
    ];
    header('Location: profil.php');
    exit;
} else {
    header('Location: login.php?erreur=1');
    exit;
}
?>
```

---

## Fichier : profil.php

```php
<?php
session_start();
// Vérifier si connecté
if (!isset($_SESSION['user'])) {
    header('Location: login.php');
    exit;
}
?>
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Profil</title>
</head>
<body>
    <h1>Bienvenue, <?php echo $_SESSION['user']['nom']; ?> !</h1>
    <p>Email : <?php echo $_SESSION['user']['email']; ?></p>
    <p>Cette page est protégée par session.</p>
    <a href="logout.php">Se déconnecter</a>
</body>
</html>
```

---

## Fichier : logout.php

```php
<?php
session_start();
session_destroy();
header('Location: login.php');
exit;
?>
```
