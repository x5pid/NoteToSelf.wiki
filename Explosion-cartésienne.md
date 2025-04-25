## Identifier les risques d'explosion cartésienne
Une explosion cartésienne arrive quand une jointure fait matcher trop de lignes d'une table avec trop de lignes d'une autre.

Les signes :
* Pas de clause ON claire (ou un ON qui match trop large).
* Jointures many-to-many.
* Utilisation accidentelle de CROSS JOIN ou JOIN sans clé unique.

``` bash
SELECT COUNT(*) FROM table_1;
SELECT COUNT(*) FROM table_2;
SELECT COUNT(*) FROM table_1 JOIN table_2 ON ...;
```

Compare le nombre de lignes. Si c’est beaucoup plus grand que prévu → drapeau rouge 🚩.

## Analyser le plan d'exécution 
Le plan d'exécution d'une requête SQL montre comment la base de données exécute la requête.
Il permet ou peut t'aider à identifier les jointures coûteuses et les opérations qui pourraient entraîner des problèmes de performance.

* **SQL Server** : Utilise SET SHOWPLAN_XML ON ou SET SHOWPLAN_TEXT ON pour obtenir le plan d'exécution.
* **MySQL** : Utilise EXPLAIN pour obtenir le plan d'exécution.

## Meilleures pratiques pour éviter les explosions
* Toujours vérifier les cardinalités des tables avant de joindre.
* Préférer des JOIN sur des clés bien définies (PK ↔ FK).
* Ajouter des filtres avant les jointures quand c’est possible.
* Attention si on a un many-to-many, transforme-le en many-to-one avec des agrégations si c'est possible.

