# Cours de bases de données

Exercices SQL sur la gestion d’un garage. Le dépôt contient des exports de schémas avec données d’exemple, un fichier de requêtes et deux fichiers de modélisation Looping.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `garage.sql` | Premier schéma : articles et véhicules |
| `garage2.sql`, `garage3.sql`, `garage4.sql` | Variantes du cas garage : clients, véhicules, ordres, factures et articles |
| `requetePart1.sql` | Requêtes d’exercice : sélections, jointures, agrégats, vues et modifications de données |
| `Looping5.loo`, `Looping_car.loo` | Fichiers de modélisation à ouvrir dans Looping |

## Utilisation

1. Créer une base d’exercice vide dans MySQL et la sélectionner dans le client SQL.
2. Importer le fichier `garage*.sql` qui correspond à l’exercice. Ces exports sont des variantes, pas une chaîne de migrations.
3. Dans `requetePart1.sql`, exécuter uniquement les requêtes correspondant au schéma choisi.

Utiliser une base jetable : les exports peuvent supprimer des tables ou des vues, et le fichier de requêtes contient notamment des `UPDATE`, `DELETE` et `ALTER TABLE`.
