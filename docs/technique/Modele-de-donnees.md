# Modèle de données

Le module stocke ses données comme documents JSON dans sa table Paheko (`module_data_caisse_especes`), via `{{:save}}`, et les relit via `{{#load}}` ou des requêtes `{{#sql}}` sur `$module.table`. La configuration est à part, dans `$module.config`.

Tous les montants et toutes les valeurs de coupures sont des entiers exprimés dans la **plus petite unité** de la monnaie (franc pour le XPF, centime pour l'euro).

## Configuration (`$module.config`)

| Clé | Contenu |
| --- | --- |
| `compte_caisse`, `compte_banque`, `compte_manquant`, `compte_excedent` | Numéros de comptes |
| `prefixe` | Préfixe de la référence de pièce |
| `devise`, `decimales` | Symbole et nombre de décimales (0 ou 2) |
| `coupures` | Liste ordonnée de `{valeur, taille, type}` (`type` : `billet` ou `piece`) |
| `asso_nom`, `asso_adresse1`, `asso_adresse2`, `asso_email`, `asso_compte`, `ville` | Identité imprimée sur les documents |

## Documents

Chaque document a un champ `type`.

### `mouvement`

| Champ | Contenu |
| --- | --- |
| `numero`, `ref_piece` | Numéro métier et référence portée par l'écriture |
| `date`, `sens`, `label`, `origine` | `sens` : `entree`, `sortie`, `remise`, `monnaie`, `ouverture`, `annulation`, `ecart` |
| `compte`, `compte_id`, `compte_libelle`, `compte_caisse` | Comptes au moment de la saisie |
| `compte_tiers` | 1 si le compte de contrepartie est un compte de tiers (classe 4) : écriture en saisie avancée |
| `id_year`, `id_project`, `id_modele` | Exercice, projet analytique, modèle utilisé |
| `detail` | Objet `{valeur: net}` par coupure, positif quand la caisse augmente |
| `net`, `total` | Net signé et valeur absolue (montant de l'écriture) |
| `statut`, `id_ecriture`, `erreur`, `code_http` | `comptabilise`, `erreur_envoi` ou `sans_ecriture` ; numéro de l'écriture |
| `deposant`, `identite`, `types_coupures` | Remise : déposant, identité et types de coupures figés |
| `annule`, `id_annule`, `motif` | Mouvement d'annulation : numéro et document annulés |
| `annule_par`, `id_annule_par` | Mouvement annulé : numéro et document de l'annulation |
| `saisi_par`, `saisi_le` | Membre et horodatage |

### Autres types

| Type | Clé | Contenu |
| --- | --- | --- |
| `audit` | — | `action`, `id_mouvement`, `numero`, `statut`, `id_ecriture`, `etat`, `commentaire`, `erreur`, `par`, `le` |
| `modele` | — | `nom`, `sens`, `compte`, `compte_id`, `id_project`, `libelle`, `origine`, `actif` |
| `controle` | — | `date`, `comptage`, `theorique`, `ecarts`, `net`, `commentaire`, `id_mouvement`, `numero_mouvement`, `par`, `le` |
| `texte_projet` | `projet_<id>` | `id_project`, `texte` (présentation dans le justificatif) |
| `justificatif` | `justificatif_<id mouvement>` | `contenu` (structure complète du justificatif figé), `par`, `le` |

## Tables Paheko lues

| Table | Usage |
| --- | --- |
| `acc_transactions`, `acc_transactions_lines` | Journal du compte de caisse, dépôt précédent, soldes. Montants en centimes |
| `acc_accounts` | Contrôle des comptes choisis, identification des comptes de caisse et de banque |
| `acc_projects` | Nom des projets analytiques |
| `acc_years` | Exercice de la remise (`id_chart`, dates) |
