# Historique des versions

## v2.8 — 21/12/2026

- Comptes de tiers (classe 4) autorisés en entrée et en sortie, dans la saisie et les modèles : remboursement en espèces de l'avance d'un membre, encaissement d'une créance. L'écriture est passée en saisie avancée (débit et crédit explicites), sans projet analytique ; la recréation et l'annulation reprennent le même compte.

## v2.7 — 10/12/2026

- Onglet « Aide » dans le module, affichant `aide.md` ; lien de documentation (`doc_url`) vers le guide utilisateur du wiki.
- Documentation technique dans `docs/technique/` : architecture, modèle de données, pièges de Paheko et Brindille, développement et publication.
- Action `wiki.yml` : publication automatique de l'aide et de la documentation technique dans le wiki.

## v2.6 — 10/12/2026

- Bordereau : l'identité de l'association et le type des coupures sont enregistrés avec chaque remise ; un bordereau réimprimé reste identique même si la configuration change.
- Justificatif : bouton « Figer » qui enregistre son contenu ; il est ensuite réaffiché tel quel. Défigeage réservé aux administrateurs, actions tracées au journal.

## v2.5 — 10/12/2026

- Contrôle de caisse : comptage par coupure, théorique révélé après saisie, mouvement « écart de contrôle » et écriture de régularisation (comptes d'écart de la configuration), historique des contrôles, dernier contrôle affiché dans l'état de la caisse.
- Journal d'audit : les incohérences avec la comptabilité (écriture supprimée ou remplacée) y sont inscrites une fois, à leur détection.

## v2.4 — 10/12/2026

- Monnaies à décimales (euro…) : symbole et nombre de décimales (0 ou 2) dans la configuration. Les montants sont comptés dans la plus petite unité de la monnaie (franc, centime), ce qui garde des calculs exacts en entiers. Les données existantes en XPF restent valables sans migration.
- Spécification : abandon de l'export CSV et de la génération PDF directe.

## v2.3 — 10/12/2026

- Préparation de la publication : licence AGPL-3.0, documentation généralisée.
- Configuration : plus de coordonnées d'association par défaut ; seul le nom de l'association Paheko est proposé.
- Saisie : seules les coupures présentes dans la configuration sont acceptées.

## v2.2 — 10/12/2026

- Correction : la case de confirmation de l'annulation était invisible (Paheko masque les cases natives). Elle est désormais générée par Paheko.
- Correction : la colonne « Supprimer » de la configuration des coupures et le statut d'un modèle utilisent des listes déroulantes, pour la même raison.
- Un mouvement annulé affiche « Annulé » dans la colonne de cohérence compta au lieu d'une alerte, et sa fiche l'explique.

## v2.1 — 10/12/2026

- Correction : le contrôle des coupures disponibles en caisse comparait la coupure stockée en texte avec un nombre et trouvait 0 unité. Il compare désormais deux entiers (saisie et annulation).
- Mise en place du dépôt git, de la documentation et de la construction automatique du zip.

## v2 — 10/12/2026

- Configuration : identité de l'association (nom, adresse, e-mail, compte bancaire, ville de signature) et type pièce ou billet par coupure.
- Saisie d'une remise : nom du déposant obligatoire.
- Fiche d'un mouvement : détail, état de l'écriture, historique, annulation par contre-passation, recréation de l'écriture.
- Bordereau de dépôt d'espèces imprimable.
- Justificatif de fonds imprimable, calculé sur le journal du compte de caisse depuis la dernière écriture caisse → banque.

## v1 (itérations 1 à 1g) — 10/12/2026

- Configuration (comptes, préfixe de référence, coupures et tailles de paquet), modèles de saisie, saisie par coupure en entrées et sorties, change de monnaie, ouverture.
- Sélecteurs de compte natifs Paheko filtrés selon le sens.
- État de la caisse avec tailles de paquet de la configuration, stock disponible affiché à la saisie, bouton « Remettre tous les paquets déposables ».
- Journal d'audit, purge réservée aux administrateurs.

## POC v1 à v3 — 10/12/2026

- Validation de la faisabilité : création d'écritures depuis un module, recalcul de la caisse, numérotation des mouvements, détection des écritures supprimées ou remplacées.
