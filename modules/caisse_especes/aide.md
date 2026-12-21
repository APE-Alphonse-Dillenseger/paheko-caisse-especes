# Aide — Caisse espèces

Ce module suit le contenu d'une caisse espèces, billet par billet et pièce par pièce. Chaque mouvement saisi met la caisse à jour et crée l'écriture correspondante dans la comptabilité.

## Premiers pas

1. **Configuration** (administrateurs) : renseignez l'identité de l'association, imprimée sur les documents de remise, vérifiez les comptes et la monnaie, puis enregistrez.
2. **Ouverture** : dans « Nouveau mouvement », choisissez le sens « Ouverture » et saisissez le contenu actuel de la caisse, coupure par coupure. L'ouverture ne crée pas d'écriture : ce montant est déjà en comptabilité.
3. **Modèles** : créez un modèle pour chaque mouvement récurrent (vente lors d'un évènement, enveloppe de l'école…) afin de ne plus ressaisir le compte, le projet et le libellé.

## Saisir un mouvement

Dans « Nouveau mouvement », choisissez d'abord un modèle s'il y en a un : la page se recharge avec le sens, le compte, le projet et le libellé préremplis. Choisissez-le avant de saisir les quantités, qui seraient perdues au rechargement.

| Sens | Quand l'utiliser | Écriture créée |
| --- | --- | --- |
| Entrée | Vente, participation, enveloppe reçue ; remboursement d'une somme due à l'association | Recette sur le compte de produit choisi, ou écriture sur le compte de tiers |
| Sortie | Dépense payée en espèces ; remboursement d'une avance faite par un membre | Dépense sur le compte de charge choisi, ou écriture sur le compte de tiers |
| Remise en banque | Dépôt d'espèces sur le compte bancaire | Virement de la caisse vers la banque |
| Change de monnaie | Échange de coupures sans changement de montant | Aucune |
| Ouverture | Contenu initial de la caisse, une seule fois | Aucune |

Pour rembourser en espèces l'avance d'un membre, choisissez « Sortie » et le compte de tiers où l'avance a été enregistrée (par exemple 4681) : la dette est soldée et la caisse diminue. Le projet analytique n'est pas utilisé sur un compte de tiers.

Pour chaque coupure, indiquez ce qui **entre** dans la caisse et ce qui en **sort**. Les colonnes « En caisse », « dont fond de caisse » et « Déposable » montrent le contenu actuel.

Exemple : un achat de 300 payé avec un billet de 1 000. Saisissez 1 en « Sort » sur la ligne 1 000, puis la monnaie rendue en « Entre » (1 × 500 et 1 × 200). Le net est de −300 : c'est le montant de la dépense.

Le total net passe au vert quand il correspond au sens choisi : positif pour une entrée, négatif pour une sortie ou une remise, nul pour un change. Une case « Sort » passe au rouge si la caisse ne contient pas assez de cette coupure.

## Remettre des espèces en banque

1. Choisissez le sens « Remise en banque », le compte bancaire et le nom du déposant.
2. Cliquez sur « Remettre tous les paquets déposables » : la colonne « Sort » se remplit avec les paquets complets (10 billets, rouleaux de 25 pièces par défaut). Ajustez si besoin, par exemple pour déposer aussi les grosses coupures d'un paquet incomplet.
3. Enregistrez, puis ouvrez la fiche du mouvement (cliquez sur son numéro).
4. Imprimez le **bordereau de dépôt d'espèces** et le **justificatif de fonds**. Sur le justificatif, complétez le texte de présentation de chaque projet si besoin (tarifs, numéro d'autorisation…), puis cliquez sur « Figer ce justificatif » pour conserver la version remise à la banque.

## Contrôler la caisse

Dans « Contrôle de caisse », comptez la caisse et saisissez le nombre d'unités de chaque coupure. Le stock théorique et l'écart n'apparaissent qu'une fois la ligne saisie, pour ne pas influencer le comptage.

En cas d'écart, le module aligne la caisse sur votre comptage et crée une écriture de régularisation : charge pour un manquant, produit pour un excédent.

## Corriger une erreur

Un mouvement enregistré ne se modifie pas. Ouvrez sa fiche et utilisez « Annuler ce mouvement » : le module crée un mouvement inverse, daté du jour, et l'écriture inverse en comptabilité. Saisissez ensuite le bon mouvement.

Ne supprimez pas dans la comptabilité une écriture créée par le module. Si c'est arrivé, la colonne « Cohérence compta » le signale ; la fiche du mouvement propose alors de recréer l'écriture ou d'annuler le mouvement.

## Journal d'audit

Toutes les actions faites dans le module y sont inscrites : saisies, annulations, contrôles, incohérences détectées, changements de configuration. Seul un administrateur peut le purger, et chaque purge y reste inscrite.
