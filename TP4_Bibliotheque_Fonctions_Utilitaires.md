# TP4 — BIBLIOTHÈQUE DE FONCTIONS UTILITAIRES
## Jour 2 Après-midi — Durée : 1h30

**Objectif :** Créer des fonctions réutilisables.

---

## Fonction 1 : Calculer l'âge

```php
<?php
function calculerAge($dateNaissance) {
    $naissance = new DateTime($dateNaissance);
    $aujourdhui = new DateTime();
    $difference = $naissance->diff($aujourdhui);
    return $difference->y;
}

echo "Âge : " . calculerAge('1998-05-15') . " ans<br>";
echo "Âge : " . calculerAge('2005-11-20') . " ans<br>";
?>
```

---

## Fonction 2 : Valider un email

```php
<?php
function validerEmail($email) {
    if (empty($email)) return false;
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) return false;
    return true;
}

$emails = ['jean@email.com', 'pasbon@', '', 'marie@email.com'];
foreach ($emails as $email) {
    echo "'$email' → " . (validerEmail($email) ? '✅ Valide' : '❌ Invalide') . "<br>";
}
?>
```

---

## Fonction 3 : Formater un prix

```php
<?php
function formaterPrix($prix, $devise = '€') {
    return number_format($prix, 2, ',', ' ') . " $devise";
}

echo formaterPrix(1234.5) . "<br>";
echo formaterPrix(99.99, '$') . "<br>";
echo formaterPrix(1000000, '€') . "<br>";
?>
```

---

## Fonction 4 : Générer un slug

```php
<?php
function genererSlug($titre) {
    $slug = strtolower($titre);
    $slug = str_replace([' ', 'é', 'è', 'ê', 'à', 'ù', 'ç'], ['-', 'e', 'e', 'e', 'a', 'u', 'c'], $slug);
    $slug = preg_replace('/[^a-z0-9-]/', '', $slug);
    return $slug;
}

echo genererSlug("Mon Super Article sur PHP !") . "<br>";
echo genererSlug("L'été à la plage") . "<br>";
?>
```

---

## Fonction 5 : Tronquer un texte

```php
<?php
function tronquerTexte($texte, $longueur = 100) {
    if (strlen($texte) <= $longueur) return $texte;
    return substr($texte, 0, $longueur) . '...';
}

$article = "PHP est un langage de script côté serveur très populaire utilisé par des millions de développeurs dans le monde entier.";
echo tronquerTexte($article, 50) . "<br>";
?>
```
