# Architecture du module

Cette page décrit **comment** le module est construit. Les règles de gestion (ce que fait le module et pourquoi) sont dans la [spécification](https://github.com/APE-Alphonse-Dillenseger/paheko-caisse-especes/blob/main/docs/specification.md) et ne sont pas répétées ici.

## Principes

- Le module est une extension Paheko écrite en **Brindille**. Il n'a pas de code serveur propre : chaque page est un gabarit exécuté par Paheko.
- Une page traite son formulaire en tête (`{{#form on="…"}}`), puis s'affiche. Une erreur (`{{:error}}`) interrompt le traitement et s'affiche avec `{{:form_errors}}`.
- Les écritures comptables passent par l'API locale de Paheko (`{{:api method="POST" path="accounting/transaction"}}`), avec les droits du membre connecté.
- La lecture de la comptabilité (justificatif, cohérence) se fait par requêtes SQL directes sur les tables `acc_*`, en lecture seule.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `module.ini` | Métadonnées, droits d'accès (`restrict_section`, `restrict_level`), lien vers la documentation |
| `index.html` | État de la caisse et derniers mouvements, avec contrôle de cohérence comptable |
| `saisie.html` | Saisie d'un mouvement : validations, numérotation, écriture, enregistrement, audit |
| `mouvement.html` | Fiche d'un mouvement : recréation de l'écriture, annulation |
| `controle.html` | Contrôle de caisse et mouvement d'écart |
| `modeles.html` | Modèles de saisie |
| `bordereau.html`, `justificatif.html` | Documents de remise, pages autonomes prévues pour l'impression |
| `audit.html` | Journal d'audit et purge |
| `config.html` | Configuration du module (administrateurs) |
| `aide.html`, `aide.md` | Aide utilisateur : `aide.html` affiche `aide.md`, aussi publié dans le wiki |
| `_nav.html` | Barre d'onglets et alerte de configuration |
| `_assets.html` | CSS et JavaScript du module, intégrés à chaque page |
| `_montant.html`, `_devise.html` | Affichage des montants et du symbole de la monnaie |
| `_sens.html`, `_action.html` | Libellés des sens de mouvement et des actions d'audit |
| `_audit_incoherence.html` | Inscription unique d'une incohérence comptable au journal |

Les fichiers préfixés par `_` sont des fragments inclus avec `{{:include file="…" param=…}}`.

## Flux d'une saisie

1. Validation des champs, du compte (sélecteur natif Paheko, puis contrôle du préfixe en SQL) et des coupures (présentes dans la configuration).
2. Calcul du net par coupure (entrées − sorties) et contrôle du stock disponible pour chaque coupure qui diminue.
3. Contrôle de cohérence entre le sens et le total net.
4. Numéro métier suivant et référence de pièce.
5. Création de l'écriture par l'API (sauf ouverture et change de monnaie).
6. Enregistrement du mouvement, puis d'une ligne d'audit, puis redirection.

Le stock n'est jamais stocké : il est recalculé en sommant le détail de tous les mouvements (`json_each` sur `$.detail`).

## JavaScript

Le script de `_assets.html` n'apporte que du confort : affichage des champs selon le sens, totaux en direct, préremplissage du libellé, calcul d'écart du contrôle. Tous les contrôles qui comptent sont refaits côté serveur.
