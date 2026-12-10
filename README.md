# paheko-caisse-especes

Extension [Paheko](https://paheko.cloud/) de gestion d'une caisse espèces pour les associations.

Chaque entrée ou sortie d'espèces est saisie avec son détail par coupure (billets et pièces), la caisse est recalculée en permanence, et l'écriture correspondante est créée automatiquement dans la comptabilité Paheko. Le module prépare aussi le bordereau de dépôt d'espèces et le justificatif de fonds demandés par la banque.

Développée par l'association des parents d'élèves de l'école Alphonse Dillenseger (Dumbéa, Nouvelle-Calédonie), elle est configurée par défaut pour le franc pacifique (XPF). Elle fonctionne aussi avec une monnaie à centimes comme l'euro : choisir 2 décimales et adapter les coupures dans la configuration, avant la première saisie.

## Fonctionnalités

- Saisie des mouvements par coupure, en colonnes « Entre en caisse » et « Sort de caisse » : entrée, sortie, remise en banque, change de monnaie, ouverture.
- Création automatique de l'écriture Paheko (sauf change de monnaie et ouverture), avec la référence de pièce `CAISSE-00001`.
- État de la caisse : stock par coupure, paquets déposables, fond de caisse.
- Modèles de saisie : compte, projet analytique, format de libellé.
- Contrôles : compte cohérent avec le sens, coupures disponibles en caisse, total net cohérent avec le sens.
- Fiche d'un mouvement : annulation par contre-passation, recréation d'une écriture supprimée, historique.
- Contrôle de cohérence avec la comptabilité : écriture supprimée ou dont le numéro a été réutilisé.
- Documents de remise en banque : bordereau de dépôt d'espèces et justificatif de fonds (journal du compte de caisse par projet analytique).
- Contrôle de caisse : comptage par coupure, écart avec le stock théorique, écriture de régularisation.
- Journal d'audit, purgeable par un administrateur de Paheko.

## Installation

1. Télécharger le zip de la dernière version depuis la page [Releases](../../releases) du dépôt (fichier `caisse_especes-vX.Y.zip`).
2. Dans Paheko : **Configuration → Extensions**, importer le zip.
3. Activer l'extension « Caisse espèces ».
4. Ouvrir l'onglet **Configuration** du module : renseigner l'identité de l'association (imprimée sur les documents de remise), vérifier les comptes (530 pour la caisse, 512A pour la banque par défaut) et adapter les coupures à votre monnaie, puis enregistrer.
5. Saisir un mouvement d'**ouverture** avec le contenu actuel de la caisse.

Pour une mise à jour, importer le nouveau zip : les données du module sont conservées.

## Droits

- Le module est accessible aux membres ayant le droit d'**écriture en comptabilité**. Pour le réserver aux trésoriers, ne donner ce droit qu'à leur catégorie de membres.
- La configuration et la purge du journal d'audit sont réservées aux **administrateurs** de Paheko (droit admin sur la configuration).

## Documentation

- [Guide utilisateur](../../wiki/Guide-utilisateur), aussi disponible dans l'onglet « Aide » du module.
- [Spécification fonctionnelle](docs/specification.md) : règles de gestion et registre des arbitrages.
- [Documentation technique](../../wiki) : architecture, modèle de données, pièges de Paheko, développement et publication.

## Structure du dépôt

| Chemin | Contenu |
| --- | --- |
| `modules/caisse_especes/` | Code du module, avec l'arborescence attendue par l'import Paheko |
| `docs/specification.md` | Spécification fonctionnelle et registre des arbitrages |
| `docs/technique/` | Documentation technique, publiée dans le wiki |
| `CHANGELOG.md` | Historique des versions |
| `.github/workflows/release.yml` | Construction du zip à chaque tag `v*` |
| `.github/workflows/wiki.yml` | Publication de l'aide et de la documentation technique dans le wiki |

## Développement

- Langage : [Brindille](https://fossil.kd2.org/paheko/doc/trunk/doc/admin/brindille.md), les gabarits de Paheko.
- Le JavaScript et le CSS sont intégrés aux pages (`_assets.html`), car Paheko ne sert pas les fichiers statiques d'un module.
- Une branche par lot de modifications, fusionnée par pull request après relecture.
- Publier une version : ajouter son entrée dans `CHANGELOG.md`, fusionner, puis créer le tag (`git tag v2.1 && git push origin v2.1`). L'action GitHub publie le zip dans la release.

Construire le zip à la main :

```sh
zip -r caisse_especes.zip modules
```

## Licence

Ce module est distribué sous licence [GNU AGPL-3.0](LICENSE), comme Paheko.
