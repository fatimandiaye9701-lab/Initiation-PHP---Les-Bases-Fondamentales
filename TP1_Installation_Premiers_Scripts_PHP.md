# TP1 — INSTALLATION ET PREMIERS SCRIPTS PHP
## Jour 1 Matin — Durée : 1h30

**Objectif :** Installer l'environnement et écrire ses premiers scripts PHP.

**Contexte :** Vous démarrez votre apprentissage de PHP. Avant de construire des applications complexes, vous devez maîtriser les bases : installation, variables, affichage, concaténation.

---

## Checklist de fin de TP

- [ ] Environnement installé (XAMPP, MAMP, WAMP ou serveur intégré)
- [ ] Premier fichier PHP créé et exécuté
- [ ] Variables de différents types déclarées
- [ ] Concaténation maîtrisée
- [ ] Différence guillemets simples/doubles comprise

---

## Partie 1 — Installation (15 min)

### Étape 1.1 — Installer l'environnement

**Windows :** Télécharger et installer XAMPP depuis https://www.apachefriends.org/fr/
**macOS :** Télécharger et installer MAMP depuis https://www.mamp.info/
**Linux :** `sudo apt install apache2 php mysql-server php-mysql`

**Alternative rapide (tous OS) :** Utiliser le serveur intégré PHP :
```bash
mkdir formation-php
cd formation-php
php -S localhost:8000
```

### Étape 1.2 — Vérifier l'installation

Créez un fichier `info.php` :
```php
<?php
phpinfo();
?>
```

Ouvrez `http://localhost:8000/info.php` dans votre navigateur. Une page violette avec toutes les informations PHP doit apparaître.

---

## Partie 2 — Premiers scripts (45 min)

### Étape 2.1 — Hello World

Créez `index.php` :
```php
<?php
echo "Bonjour le monde !";
?>
```

**Résultat attendu :** La page affiche "Bonjour le monde !"

---

### Étape 2.2 — Variables et types

```php
<?php
$nom = "Jean Dupont";
$age = 25;
$prix = 19.99;
$estAdmin = true;

echo "Nom : $nom<br>";
echo "Âge : $age ans<br>";
echo "Prix : $prix €<br>";
echo "Admin : $estAdmin<br>";

echo "Type de nom : " . gettype($nom) . "<br>";
echo "Type de âge : " . gettype($age) . "<br>";
echo "Type de prix : " . gettype($prix) . "<br>";
?>
```

**Résultat attendu :**
```
Nom : Jean Dupont
Âge : 25 ans
Prix : 19.99 €
Admin : 1
Type de nom : string
Type de âge : integer
Type de prix : double
```

---

### Étape 2.3 — Concaténation et guillemets

```php
<?php
$prenom = "Marie";
$nom = "Martin";

// Concaténation avec le point
echo "Bonjour " . $prenom . " " . $nom . "<br>";

// Guillemets simples (pas d'interprétation)
echo 'Guillemets simples : Bonjour $prenom<br>';

// Guillemets doubles (interprétation)
echo "Guillemets doubles : Bonjour $prenom<br>";

// Exercice : afficher "Je m'appelle Marie Martin et j'ai 30 ans"
$age = 30;
echo "Je m'appelle $prenom $nom et j'ai $age ans<br>";
?>
```

**Résultat attendu :**
```
Bonjour Marie Martin
Guillemets simples : Bonjour $prenom
Guillemets doubles : Bonjour Marie
Je m'appelle Marie Martin et j'ai 30 ans
```

---

### Étape 2.4 — Mini-exercice

Créez une carte d'identité virtuelle :

```php
<?php
$nomComplet = "Sophie Laurent";
$age = 28;
$ville = "Lyon";
$profession = "Développeuse web";

echo "<h2>Carte d'identité</h2>";
echo "<p>Nom complet : <strong>$nomComplet</strong></p>";
echo "<p>Âge : <strong>$age ans</strong></p>";
echo "<p>Ville : <strong>$ville</strong></p>";
echo "<p>Profession : <strong>$profession</strong></p>";
?>
```

---

## Exercices supplémentaires (30 min)

### Exercice 1 : Calculateur d'âge
```php
<?php
$anneeNaissance = 1998;
$anneeActuelle = 2026;
$ageCalcule = $anneeActuelle - $anneeNaissance;
echo "Vous avez $ageCalcule ans en $anneeActuelle.";
?>
```

### Exercice 2 : Convertisseur de température
```php
<?php
$celsius = 25;
$fahrenheit = ($celsius * 9/5) + 32;
echo "$celsius°C = $fahrenheit°F";
?>
```
