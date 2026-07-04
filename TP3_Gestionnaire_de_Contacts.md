# TP3 — GESTIONNAIRE DE CONTACTS (TABLEAUX ET BOUCLES)
## Jour 2 Matin — Durée : 1h30

**Objectif :** Maîtriser les tableaux associatifs et les boucles foreach.

**Contexte :** Vous créez un gestionnaire de contacts pour l'entreprise.

---

## Partie 1 — Créer le tableau de contacts (20 min)

```php
<?php
$contacts = [
    ['nom' => 'Dupont', 'prenom' => 'Jean', 'tel' => '0601020304', 'email' => 'jean@email.com', 'ville' => 'Paris'],
    ['nom' => 'Martin', 'prenom' => 'Marie', 'tel' => '0605060708', 'email' => 'marie@email.com', 'ville' => 'Lyon'],
    ['nom' => 'Bernard', 'prenom' => 'Paul', 'tel' => '0609101112', 'email' => 'paul@email.com', 'ville' => 'Marseille'],
    ['nom' => 'Petit', 'prenom' => 'Sophie', 'tel' => '0613141516', 'email' => 'sophie@email.com', 'ville' => 'Paris'],
    ['nom' => 'Robert', 'prenom' => 'Luc', 'tel' => '0617181920', 'email' => 'luc@email.com', 'ville' => 'Lyon'],
];

echo "<h2>Liste des contacts (" . count($contacts) . ")</h2>";
?>
```

---

## Partie 2 — Afficher les contacts (20 min)

```php
<table border='1' cellpadding='8' cellspacing='0'>
    <tr style='background-color:#eee;'>
        <th>Nom</th>
        <th>Prénom</th>
        <th>Téléphone</th>
        <th>Email</th>
        <th>Ville</th>
    </tr>
    <?php foreach ($contacts as $contact): ?>
    <tr>
        <td><?php echo $contact['nom']; ?></td>
        <td><?php echo $contact['prenom']; ?></td>
        <td><?php echo $contact['tel']; ?></td>
        <td><?php echo $contact['email']; ?></td>
        <td><?php echo $contact['ville']; ?></td>
    </tr>
    <?php endforeach; ?>
</table>
```

---

## Partie 3 — Rechercher un contact (25 min)

```php
<?php
$recherche = 'Paris'; // Mot recherché

echo "<h3>Contacts trouvés pour : $recherche</h3>";

$trouves = 0;
foreach ($contacts as $contact) {
    if ($contact['ville'] == $recherche || 
        stripos($contact['nom'], $recherche) !== false || 
        stripos($contact['prenom'], $recherche) !== false) {
        echo "<p>✅ {$contact['prenom']} {$contact['nom']} — {$contact['tel']} — {$contact['ville']}</p>";
        $trouves++;
    }
}

if ($trouves == 0) {
    echo "<p>Aucun contact trouvé.</p>";
} else {
    echo "<p>$trouves contact(s) trouvé(s).</p>";
}
?>
```

---

## Partie 4 — Statistiques (25 min)

```php
<?php
// Compter par ville
$villes = [];
foreach ($contacts as $contact) {
    $ville = $contact['ville'];
    if (!isset($villes[$ville])) {
        $villes[$ville] = 0;
    }
    $villes[$ville]++;
}

echo "<h3>Contacts par ville</h3>";
foreach ($villes as $ville => $nombre) {
    echo "<p>$ville : $nombre contact(s)</p>";
}
?>
```
