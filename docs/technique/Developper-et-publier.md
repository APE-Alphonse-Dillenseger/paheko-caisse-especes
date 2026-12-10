# Développer et publier

## Environnement de test

Ne testez jamais sur l'instance de production d'une association : le module crée de vraies écritures.

- Le plus simple est une instance Paheko de test, auto-hébergée (par exemple l'image Docker communautaire de Paheko) ou une association d'essai sur un hébergeur.
- Créez un plan comptable avec au moins un compte de caisse (530), un compte bancaire (512A), un compte de produit (707) et un de charge (6068), et un exercice ouvert.
- Importez le zip du module (voir ci-dessous), configurez-le, puis saisissez une ouverture.

## Construire le zip à la main

L'import Paheko attend l'arborescence `modules/caisse_especes/` à la racine du zip :

```sh
zip -r caisse_especes.zip modules
```

## Organisation du travail

- Une branche par lot de modifications, fusionnée par pull request après relecture.
- Chaque PR met à jour `CHANGELOG.md`, et `docs/specification.md` si une règle de gestion change.
- Les PR et le dépôt sont publics : aucune donnée propre à une association (coordonnées, numéros de compte) dans le code, les commits ou les PR.

## Documentation

| Contenu | Fichier source | Publication |
| --- | --- | --- |
| Présentation, installation | `README.md` | Page d'accueil du dépôt |
| Règles de gestion, arbitrages | `docs/specification.md` | Dépôt |
| Aide utilisateur | `modules/caisse_especes/aide.md` | Onglet « Aide » du module et page wiki « Guide utilisateur » |
| Documentation technique | `docs/technique/*.md` | Pages wiki « Technique » |

Le wiki est publié automatiquement par l'action `wiki.yml` à chaque modification de ces fichiers sur `main`. Ne modifiez pas le wiki directement : vos changements seraient écrasés.

## Publier une version

1. Ajouter l'entrée de la version en tête de `CHANGELOG.md`, avec un titre de la forme `## vX.Y — JJ/MM/AAAA` (l'action en extrait les notes de version).
2. Fusionner sur `main`.
3. Sur GitHub, créer une release avec un nouveau tag `vX.Y` sur `main`.
4. L'action `release.yml` construit `caisse_especes-vX.Y.zip` et le joint à la release.
