# Module Paheko « Caisse espèces » — Spécification fonctionnelle

État au 10/12/2026, version v2.1. Cette spécification reprend le doc de travail rédigé pendant la conception ; c'est désormais ce fichier qui fait référence.

## Contexte et objectifs

Le module remplace un classeur Excel de suivi de caisse par coupure, utilisé par le trésorier d'une association de parents d'élèves. Il doit permettre de :

- saisir chaque entrée ou sortie d'espèces avec son détail par coupure ;
- connaître à tout moment le contenu théorique de la caisse, pour la vérifier ;
- préparer le bordereau de dépôt d'espèces et le justificatif de fonds demandés par la banque ;
- créer automatiquement l'écriture correspondante dans la comptabilité Paheko ;
- conserver un journal d'audit ;
- rester utilisable par le prochain trésorier, sans serveur ni compte personnel à transmettre.

## Architecture technique

| Sujet | Choix |
| --- | --- |
| Hébergement | Extension (module) dans l'instance Paheko de l'association, sans serveur supplémentaire |
| Langage | Brindille ; JavaScript et CSS intégrés aux pages (`_assets.html`) car les fichiers statiques d'un module ne sont pas servis |
| Authentification | Comptes Paheko |
| Droits | `restrict_section=accounting`, `restrict_level=write` : à réserver aux trésoriers par les droits de leur catégorie. Configuration et purge de l'audit : administrateurs de Paheko (`config` / `admin`) |
| Stockage | Documents JSON du module (mouvements, modèles, audit, textes de projet) ; configuration dans `$module.config` |
| Comptabilité | Appel local à l'API Paheko `accounting/transaction` avec les droits de l'utilisateur connecté ; lecture directe des tables `acc_*` pour le justificatif |
| Réseau | Connexion toujours disponible : pas de mode hors ligne |
| Code source | Ce dépôt ; zip construit à chaque tag par l'action GitHub |

## Concepts

La caisse n'est jamais saisie directement : son contenu se déduit de la somme des mouvements.

| Concept | Définition |
| --- | --- |
| Coupure | Billet ou pièce suivi, avec sa taille de paquet et son type (configuration) |
| Plus petite unité | Unité dans laquelle le module compte tous les montants et toutes les valeurs : le franc pour le XPF (0 décimale), le centime pour l'euro (2 décimales). Tous les calculs se font en entiers |
| Mouvement | Changement du contenu de la caisse à une date : sens, libellé, contrepartie, net par coupure |
| Net par coupure | Unités entrées moins unités sorties ; positif quand la caisse augmente |
| Stock | Somme des nets d'une coupure sur tous les mouvements |
| Paquets déposables | Partie entière de stock / taille de paquet (10 billets, rouleaux de 25 pièces par défaut) |
| Fond de caisse | Stock modulo taille de paquet |

## Sens de mouvement

| Sens | Total net attendu | Écriture Paheko | Compte de contrepartie |
| --- | --- | --- | --- |
| Entrée | Positif | Recette : 530 / produit ; saisie avancée 530 / tiers pour un compte de classe 4 | Classe 7 ou 4 |
| Sortie | Négatif | Dépense : charge / 530 ; saisie avancée tiers / 530 pour un compte de classe 4 | Classe 6 ou 4 |
| Remise en banque | Négatif | Virement : banque / 530 | 51x (512A par défaut) ; déposant obligatoire |
| Change de monnaie | Nul | Aucune | — |
| Ouverture | Positif, entrées uniquement | Aucune | — ; seulement pour le premier mouvement |
| Annulation | Inverse du mouvement annulé | Écriture inverse, si l'écriture d'origine existe | Celui du mouvement annulé |
| Écart de contrôle | Écart entre comptage et stock théorique | Manquant : charge / 530 ; excédent : 530 / produit ; aucune si l'écart de montant est nul | Comptes d'écart de la configuration (658 / 758 par défaut) |

Exemple de sortie avec monnaie rendue : achat de 300 payé avec un billet de 1 000 → sort 1 × 1 000, entre 1 × 500 et 1 × 200, net −300.

## Règles de gestion

- Le montant de l'écriture est la valeur absolue du net, recalculée côté serveur, puis convertie de la plus petite unité en unités de la monnaie pour l'API Paheko.
- Le compte choisi doit exister et correspondre au sens (sélecteurs natifs Paheko filtrés sur `7*`, `6*`, `51*`).
- Seules les coupures présentes dans la configuration sont acceptées.
- Une sortie, une remise, un change ou une annulation ne peut pas retirer plus d'unités d'une coupure qu'il n'y en a en caisse.
- Chaque mouvement a un numéro propre (1, 2, 3…) et l'écriture porte la référence de pièce `<préfixe><numéro sur 5 chiffres>`.
- Le projet analytique est porté par la ligne de produit ou de charge. Il n'est jamais porté par un compte de tiers ni lors d'une remise (comptes de bilan).
- Un compte de tiers (classe 4) permet de régler une dette en espèces (remboursement de l'avance d'un membre : 4681 / 530) ou d'encaisser une créance. L'écriture est alors passée en saisie avancée, débit et crédit explicites.
- Un mouvement enregistré ne se modifie pas : une erreur se corrige par annulation (mouvement inverse daté du jour, motif obligatoire).
- Le module détecte une écriture supprimée ou dont le numéro a été réutilisé (référence de pièce différente) et permet de la recréer.
- Un modèle de saisie préremplit sens, compte, projet, origine et libellé (`{date}`, `{complement}`) ; modifier un modèle ne change pas les mouvements existants.

## Configuration

| Paramètre | Valeur par défaut |
| --- | --- |
| Compte de caisse | 530 |
| Compte bancaire proposé pour les remises | 512A |
| Comptes d'écart de caisse (manquant / excédent) | 658 / 758 |
| Préfixe de référence | CAISSE- |
| Monnaie | Symbole (XPF) et nombre de décimales (0 ou 2) ; les décimales ne peuvent plus changer une fois des mouvements enregistrés |
| Coupures (valeur, type, taille de paquet) | Billets 10 000, 5 000, 1 000, 500 (paquets de 10) ; pièces 200, 100, 50, 20, 10, 5 (rouleaux de 25) |
| Identité de l'association | Nom (celui de l'association Paheko est proposé), adresse, e-mail, compte bancaire, ville de signature ; aucune valeur par défaut |

## Documents de remise en banque

### Bordereau de dépôt d'espèces

En-tête de l'association, puis pièces et billets (dans l'ordre de la configuration) avec nombre, montant et sous-total, puis total, nom du déposant et cadre pour le tampon de l'OPT. Généré à partir du détail de la remise. L'identité de l'association et le type de chaque coupure sont enregistrés avec la remise : un bordereau réimprimé plus tard reste identique même si la configuration change.

### Justificatif de fonds

- Construit à partir du journal du compte de caisse dans Paheko, pour couvrir aussi les écritures antérieures au module.
- Période : depuis la dernière écriture qui crédite la caisse et débite un compte 51x (dépôt précédent), jusqu'à la remise.
- Montants : Paheko stocke la comptabilité en centimes ; ils sont convertis dans la plus petite unité de la monnaie (division par 100 sans décimales, par 1 avec 2 décimales).
- Soldes : début de période, mouvements de la période, solde avant remise, remise, solde après remise.
- Une partie par projet analytique (celui de la ligne de contrepartie), avec toutes les lignes de la période, entrées et sorties, et le solde du projet ; les lignes sans projet à la fin.
- Texte de présentation par projet (tarifs, numéro d'autorisation…), saisi à l'écran et mémorisé.
- Signature : ville de la configuration, date de la remise, déposant mandataire sur le compte.
- Le justificatif est calculé à chaque affichage tant qu'il n'est pas figé. Le trésorier le fige une fois les textes vérifiés : son contenu (soldes, lignes, textes) est alors enregistré et réaffiché tel quel. Seul un administrateur de Paheko peut le défiger ; ces deux actions sont tracées.
- Les pièces jointes (arrêté d'autorisation d'une loterie, par exemple) restent jointes à la main : un module ne peut pas envoyer de fichier par l'API.

## Contrôle de caisse

- Le trésorier saisit le nombre compté de chaque coupure ; le stock théorique et l'écart d'une coupure ne s'affichent qu'une fois son comptage saisi, pour ne pas influencer le comptage.
- Toutes les coupures de la configuration doivent être comptées (0 s'il n'y en a pas).
- Sans écart, le contrôle est simplement enregistré. Avec un écart, un mouvement « écart de contrôle » aligne la caisse sur le comptage, coupure par coupure, et une écriture de régularisation est créée pour l'écart de montant.
- Un écart de répartition sans écart de montant (par exemple deux pièces de 50 comptées à la place d'une pièce de 100) crée le mouvement sans écriture.
- Chaque contrôle est conservé (comptage, théorique, écarts, commentaire) et l'état de la caisse affiche la date et le résultat du dernier.

## Journal d'audit

Chaque action est tracée : création, annulation, recréation d'écriture, échec, contrôle de caisse, configuration, modèles, textes de projet, purge. Une incohérence avec la comptabilité (écriture supprimée ou remplacée) est inscrite une fois, quand elle est détectée à l'affichage de l'état de la caisse ou de la fiche du mouvement. Le journal n'est jamais modifié ; un administrateur peut le purger (en totalité ou avant une date), et la purge elle-même reste tracée.

Limite assumée : un administrateur Paheko peut techniquement modifier les données du module. La garantie forte reste la comptabilité Paheko.

## Registre des arbitrages

| Date | Décision |
| --- | --- |
| 21/12/2026 | Comptes de tiers (classe 4) autorisés en entrée et en sortie, pour régler une dette ou encaisser une créance en espèces |
| 10/12/2026 | Abandon de l'export CSV des mouvements et de la génération PDF directe : l'impression des pages suffit |
| 10/12/2026 | Monnaies à décimales : montants comptés dans la plus petite unité de la monnaie, nombre de décimales en configuration (0 ou 2) |
| 10/12/2026 | Documentation : une seule source dans le dépôt ; aide utilisateur et documentation technique publiées dans le wiki par une action |
| 10/12/2026 | Dépôt git public sous licence AGPL-3.0 ; zip construit par une action à chaque tag |
| 10/12/2026 | Justificatif construit sur le journal du compte de caisse Paheko, depuis la dernière écriture caisse → banque ; il liste entrées et sorties |
| 10/12/2026 | Déposant saisi à chaque remise ; il signe le justificatif comme mandataire sur le compte |
| 10/12/2026 | Purge du journal d'audit réservée aux administrateurs de Paheko, et tracée |
| 10/12/2026 | Gestion de plusieurs caisses reportée ; chaque mouvement enregistre déjà son compte de caisse |
| 10/12/2026 | Saisie en entrées et sorties par coupure ; sens « Change de monnaie » sans écriture |
| 10/12/2026 | Écart de caisse : écriture automatique 658 / 530 ou 530 / 758, comptes configurables |
| 10/12/2026 | Envoi direct en comptabilité, sans brouillon |
| 10/12/2026 | Remise en banque : virement direct 530 → compte bancaire choisi, sans passer par le 58 |
| 10/12/2026 | Pas de reprise de l'historique Excel : mouvement d'ouverture avec le stock actuel |
| 10/12/2026 | Accès réservé aux trésoriers, par les droits de leur catégorie de membres |
| 10/12/2026 | Pas de double comptage ni de signature pour les espèces remises par l'école |
| 10/12/2026 | Comptes choisis via des modèles de saisie (par exemple ventes en 707) |
| 04/12/2026 | Module Brindille dans l'instance Paheko, plutôt qu'une application hébergée à part |
| 04/12/2026 | La caisse est toujours déduite des mouvements, jamais saisie |

## Reste à faire

| Fonctionnalité | Priorité |
| --- | --- |
| Justificatif sur une période à cheval sur deux exercices | 2 |
| Gestion de plusieurs caisses | 3 |
