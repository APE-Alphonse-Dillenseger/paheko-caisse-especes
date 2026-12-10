# Pièges de Paheko et Brindille

Ces comportements ont été découverts en testant le module. Ils ne sont pas tous documentés par Paheko.

| Piège | Conséquence | Solution retenue |
| --- | --- | --- |
| Les fichiers statiques d'un module (`.js`, `.css`) ne sont pas servis | Le script et les styles ne se chargent pas | CSS et JavaScript intégrés dans `_assets.html`, inclus dans chaque page |
| Les commentaires Brindille s'écrivent `{{* … *}}` | `{* … *}` s'affiche tel quel dans la page | Toujours `{{* … *}}` |
| Paheko masque les cases à cocher natives et les redessine avec son propre balisage | Une case écrite en HTML est invisible | Cases générées par `{{:input type="checkbox"}}`, ou listes déroulantes |
| Les conditions Brindille n'acceptent pas les parenthèses | Erreur d'analyse du gabarit | Conditions imbriquées, ou variable intermédiaire |
| Une case vide d'un formulaire n'est pas un nombre | `"" < 0` est vrai en PHP 8 | Conversion par `|intval` avant toute comparaison |
| Les clés renvoyées par `json_each` sont du texte | `j.key = 10000` ne trouve rien | `CAST(j.key AS INTEGER) = :valeur` avec un paramètre entier |
| La configuration enregistrée par `{{:save key="config"}}` n'est pas dans la table du module | Une requête SQL sur la table ne la trouve pas | Valeurs de configuration lues dans `$module.config` puis injectées dans la requête (entiers uniquement) |
| `{{:save}}` fusionne avec le document existant | Une liste raccourcie garde ses anciens éléments | `replace=true` pour la configuration |
| `{{:delete}}` refuse d'être appelé sans paramètre | Erreur « Missing parameters » | Filtre explicite (`type="audit"`, `id=…`) |
| Paheko réutilise le numéro d'une écriture supprimée si c'était la dernière | Un mouvement semble lié à une écriture qui n'est pas la sienne | Référence de pièce unique sur chaque écriture, comparée à l'affichage |
| Un sélecteur de compte natif renvoie `[id du compte => libellé]` | Le numéro de compte n'est pas directement disponible | Lecture de la clé, puis du numéro dans `acc_accounts` |
| Les montants de la comptabilité sont stockés en centimes, quelle que soit la monnaie | Facteur 100 en XPF | Division par 100 sans décimales, par 1 avec 2 décimales |
| La session de développement ne peut pas pousser de tag | Le tag de version se crée depuis GitHub | Release créée depuis l'interface GitHub, qui déclenche l'action |
