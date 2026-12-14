# ifocop2021

Exercices et exemples de cours sur JavaScript, le DOM et jQuery. Chaque exercice est une page HTML autonome : l'énoncé figure en commentaire dans la page, suivi du code de réponse lorsque l'exercice a été traité.

## Stack

- HTML, CSS, JavaScript natif
- jQuery 3.4.1 (copie locale `jquery.js` dans les dossiers du cours jQuery)

Pas de `package.json`, pas de build, pas de dépendance à installer.

## Index

### `JS/` — algorithmique en JavaScript

| Fichiers | Contenu |
| --- | --- |
| `Exercice 24.html` à `Exercice 33.html` (et `Exercice 27bis.html`) | 11 exercices : saisies avec `prompt()`, contrôles avec `isNaN()`, boucles `while`, tableaux, événements `onclick` |
| `latour` | référence de sous-module git sans contenu (voir « Points à confirmer ») |

### `DOM/` — objets JavaScript et DOM

| Dossier | Contenu |
| --- | --- |
| `DOM/` (racine) | « Les Objets » : `exercice - 01.html` à `exercice - 08.html`, plus deux variantes suffixées `CVC` |
| `DOM/2 - Le Prototypage/` | 2 exercices sur les prototypes et `Object` |
| `DOM/3 - Les Objets Fondamentaux/` | exercices 01 à 04 (objets natifs comme `Math`), avec des variantes suffixées `cvc` |
| `DOM/4 - Le Modele Objet du Document/` | exercices 01 à 23 sur `window`, `console` et la manipulation du document |
| `DOM/4 - Le Modele Objet du Document correct/` | les mêmes exercices, la plupart suffixés `_fait`, avec des variantes (`13_bis`, `19-03` à `19-12`, `20-bis`) et deux images utilisées par les pages |
| `DOM/exp/` | exemples de cours sur les objets : premiers objets, `this`, `for...in`, descripteurs de propriétés, fonctions constructeurs et héritage, `Object.create`, prototypes, `null`, objet `console`, canvas, morpion ; contient aussi `git-snippets.md`, un aide-mémoire de commandes git |
| `DOM/exp/dom/` | exemples de cours sur le DOM : ciblage, création, ajout et retrait d'éléments, attributs et classes, styles, événements (clic, clavier, souris, défilement, glisser-déposer), `addEventListener`, `setTimeout`, `setInterval`, canvas |

### `cours jQuery/`

| Dossier | Contenu |
| --- | --- |
| `Introduction/` | 5 étapes (`introduction-1.html` à `introduction-5.html`), chacune avec son script `monoutil-N.js` |
| `Exemples-cours/` | 2 exemples (`Exemple-01.html`, `Exemple-02.html`) |
| `Exercices/` | 25 exercices répartis par thème (tableau ci-dessous), avec les feuilles de style et polices partagées dans `src/` |
| `Exercices-corrections/` | corrections des exercices 01 à 06 uniquement |

Thèmes de `cours jQuery/Exercices/` :

| Dossier | Exercices |
| --- | --- |
| `1-Cibler` | 01 à 04 |
| `2-Notions_importantes` | 05 à 09 |
| `3-Evenements` | 10 à 14 |
| `4-Propriete_de_style` | 15 |
| `5-Manipulation` | 16 et 17 |
| `6-Animations_et_effets` | 18 à 20 |
| `7-jQuery_UI` | 21 à 25 |

## Installation

```bash
git clone https://github.com/Oualid-coder/ifocop2021.git
cd ifocop2021
```

## Lancement

Ouvrir la page HTML voulue dans un navigateur. Beaucoup d'exercices affichent leur résultat dans des boîtes de dialogue (`alert`, `prompt`) ou dans la console du navigateur.

## Tests

Aucun test dans le dépôt.

## Variables d'environnement

Aucune.

## Points à confirmer

- **`JS/latour`** : ce chemin est enregistré comme sous-module git (gitlink) sans fichier `.gitmodules`. Le dossier est donc vide après un clone. Le commit référencé (`2cc06e3`) appartient à l'historique de ce même dépôt, ce qui évoque un dépôt imbriqué ajouté par erreur.
- **Suffixes `CVC`, `cvc`, `N`, `bis`** dans les noms de fichiers : leur signification n'est pas documentée.
- **Avancement** : le dépôt n'indique pas quels exercices sont terminés ; seuls le suffixe `_fait` et le dossier `Exercices-corrections` donnent une indication.
- **Origine des énoncés** : le nom du dépôt évoque une formation suivie en 2021, mais aucun fichier ne précise l'organisme, le programme ou l'auteur des énoncés et des exemples de cours.
- Les pages n'ont pas été exécutées pour rédiger cet index.
