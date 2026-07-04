# TP6 — GALERIE D'IMAGES AVEC UPLOAD
## Jour 3 Après-midi — Durée : 1h30

**Objectif :** Créer un système d'upload d'images avec validation et galerie.

---

## Structure

```
galerie/
├── index.php       (formulaire + galerie)
├── upload.php      (traitement de l'upload)
└── uploads/        (dossier des images)
```

---

## Fichier : index.php

```php
<?php
$dossier = 'uploads/';
$images = glob($dossier . '*.{jpg,jpeg,png,gif}', GLOB_BRACE);
?>
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Galerie d'images</title>
    <style>
        body { font-family: Arial; max-width: 900px; margin: 0 auto; padding: 20px; }
        .galerie { display: flex; flex-wrap: wrap; gap: 15px; margin-top: 20px; }
        .galerie img { width: 200px; height: 200px; object-fit: cover; border-radius: 5px; box-shadow: 0 2px 5px rgba(0,0,0,0.2); }
        .galerie .item { text-align: center; }
        .message { padding: 10px; border-radius: 5px; margin: 10px 0; }
        .success { background: #d4edda; color: #155724; }
        .error { background: #f8d7da; color: #721c24; }
    </style>
</head>
<body>
    <h1>📸 Galerie d'images</h1>
    
    <?php if (isset($_GET['success'])): ?>
        <div class="message success">✅ Image uploadée avec succès !</div>
    <?php endif; ?>
    <?php if (isset($_GET['erreur'])): ?>
        <div class="message error">❌ <?php echo htmlspecialchars($_GET['erreur']); ?></div>
    <?php endif; ?>
    
    <form method="POST" action="upload.php" enctype="multipart/form-data">
        <input type="file" name="image" accept="image/*" required>
        <button type="submit">Uploader</button>
    </form>
    
    <div class="galerie">
        <?php if (count($images) > 0): ?>
            <?php foreach ($images as $image): ?>
                <div class="item">
                    <img src="<?php echo $image; ?>" alt="Image">
                    <p><?php echo basename($image); ?></p>
                </div>
            <?php endforeach; ?>
        <?php else: ?>
            <p>Aucune image dans la galerie.</p>
        <?php endif; ?>
    </div>
</body>
</html>
```

---

## Fichier : upload.php

```php
<?php
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    header('Location: index.php');
    exit;
}

$dossier = 'uploads/';

// Créer le dossier s'il n'existe pas
if (!is_dir($dossier)) {
    mkdir($dossier, 0755, true);
}

$fichier = $_FILES['image'];

// Vérifier les erreurs
if ($fichier['error'] !== UPLOAD_ERR_OK) {
    header('Location: index.php?erreur=Erreur lors de l\'upload');
    exit;
}

// Vérifier le type
$typesAutorises = ['image/jpeg', 'image/png', 'image/gif'];
$infoFichier = finfo_open(FILEINFO_MIME_TYPE);
$typeDetecte = finfo_file($infoFichier, $fichier['tmp_name']);
finfo_close($infoFichier);

if (!in_array($typeDetecte, $typesAutorises)) {
    header('Location: index.php?erreur=Type de fichier non autorisé (JPG, PNG, GIF uniquement)');
    exit;
}

// Vérifier la taille (2 Mo max)
if ($fichier['size'] > 2 * 1024 * 1024) {
    header('Location: index.php?erreur=Fichier trop volumineux (max 2 Mo)');
    exit;
}

// Générer un nom unique
$extension = pathinfo($fichier['name'], PATHINFO_EXTENSION);
$nomUnique = uniqid('img_') . '_' . time() . '.' . $extension;
$destination = $dossier . $nomUnique;

// Déplacer le fichier
if (move_uploaded_file($fichier['tmp_name'], $destination)) {
    header('Location: index.php?success=1');
} else {
    header('Location: index.php?erreur=Erreur lors de la sauvegarde');
}
exit;
?>
```
