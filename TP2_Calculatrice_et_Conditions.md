# TP2 — CALCULATRICE ET CONDITIONS
## Jour 1 Après-midi — Durée : 1h30

**Objectif :** Maîtriser les opérateurs et les structures conditionnelles.

**Contexte :** Vous devez créer une calculatrice simple et des scripts de vérification.

---

## Checklist de fin de TP

- [ ] Calculatrice avec les 4 opérations fonctionnelle
- [ ] Conditions if/else maîtrisées
- [ ] Switch utilisé pour les jours de la semaine
- [ ] Table de multiplication créée

---

## Partie 1 — Calculatrice (30 min)

```php
<?php
// Simuler des valeurs (dans le TP3, elles viendront d'un formulaire)
$a = 15;
$b = 4;
$operation = '+'; // Changez cette valeur pour tester : '+', '-', '*', '/'

echo "<h2>Calculatrice</h2>";
echo "<p>$a $operation $b = ";

if ($operation == '+') {
    echo $a + $b;
} elseif ($operation == '-') {
    echo $a - $b;
} elseif ($operation == '*') {
    echo $a * $b;
} elseif ($operation == '/') {
    if ($b != 0) {
        echo $a / $b;
    } else {
        echo "Erreur : division par zéro !";
    }
} else {
    echo "Opération non reconnue";
}
echo "</p>";
?>
```

**Résultat attendu (avec $operation = '+') :** `15 + 4 = 19`

---

## Partie 2 — Vérification d'âge (15 min)

```php
<?php
$age = 17;

echo "<h2>Vérification d'âge</h2>";

if ($age < 12) {
    echo "Vous êtes un enfant.";
} elseif ($age >= 12 && $age < 18) {
    echo "Vous êtes un adolescent.";
} elseif ($age >= 18 && $age < 65) {
    echo "Vous êtes un adulte.";
} else {
    echo "Vous êtes un senior.";
}

echo "<br>";

// Avec opérateur ternaire
$categorie = ($age >= 18) ? "majeur" : "mineur";
echo "Statut : $categorie";
?>
```

**Résultat attendu (avec $age = 17) :** `Vous êtes un adolescent. Statut : mineur`

---

## Partie 3 — Jour de la semaine avec switch (15 min)

```php
<?php
$numeroJour = 4; // 1 = Lundi, 7 = Dimanche

echo "<h2>Jour de la semaine</h2>";

switch ($numeroJour) {
    case 1: echo "Lundi"; break;
    case 2: echo "Mardi"; break;
    case 3: echo "Mercredi"; break;
    case 4: echo "Jeudi"; break;
    case 5: echo "Vendredi"; break;
    case 6: echo "Samedi"; break;
    case 7: echo "Dimanche"; break;
    default: echo "Numéro invalide (1-7)";
}
?>
```

**Résultat attendu (avec $numeroJour = 4) :** `Jeudi`

---

## Partie 4 — Table de multiplication (30 min)

```php
<?php
$nombre = 7;

echo "<h2>Table de multiplication de $nombre</h2>";
echo "<table border='1' cellpadding='5'>";
for ($i = 1; $i <= 10; $i++) {
    $resultat = $nombre * $i;
    echo "<tr><td>$nombre × $i</td><td>=</td><td>$resultat</td></tr>";
}
echo "</table>";
?>
```
