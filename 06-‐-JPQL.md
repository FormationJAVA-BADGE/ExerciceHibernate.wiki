JPQL (Java Persistence Query Language) est un langage de requête dédié
aux applications utilisant JPA (Java Persistence API). Il a été
introduit pour la première fois dans la version 1.0 de JPA en 2006. Il
permet aux développeurs de requêter les données stockées dans une base
de données relationnelle en utilisant une syntaxe similaire à celle de
SQL, mais orientée objet. Cela signifie que les requêtes JPQL sont
formulées en utilisant des classes et des objets plutôt que des tables
et des colonnes.

L'avantage de JPQL est qu'il permet de requêter les données de manière
abstraite sans tenir compte de la structure physique de la base de
données. Cela signifie que si la structure de la base de données change,
vous n'aurez probablement pas à modifier vos requêtes JPQL.

Voici la syntaxe générale d'une requête JPQL :

``` {.sql language="SQL"}
SELECT [DISTINCT] { [alias.]field [AS column_alias], ... | [alias.]field.* | field(alias), ... }
FROM Entity_Name [alias]
[JOIN [FETCH] join_association [alias] ON conditional_expression]
[WHERE conditional_expression]
[GROUP BY { [alias.]field, ... | field(alias), ... } ]
[HAVING conditional_expression]
[ORDER BY { [alias.]field [ASC|DESC], ... | field(alias) [ASC|DESC], ... } ]
```

Voici un exemple de requête JPQL simple :

    SELECT e FROM Employee e WHERE e.salary > 50000

Cette requête sélectionne tous les employés dont le salaire est
supérieur à 50000. Le nom de la classe Entity est Employee et elle est
désignée par le alias e.

JPQL est très utile pour les applications qui utilisent JPA pour gérer
les données persistées, car il permet de requêter ces données de manière
simple et efficace. Il est facile à apprendre pour les développeurs
expérimentés en SQL et peut également être utilisé pour effectuer des
requêtes complexes avec des jointures et des agrégats.
