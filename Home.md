Les entreprises ont besoin de manipuler et stocker des données souvent dans des bases de données
relationnelles. Pour répondre à ce besoin, de nombreux outils ont vu le jour, Hibernate, TopLink, JDO
(Java Data Object)... un besoin de normalisation s'est fait vite ressentir. Java propose alors une norme
Java Api Persitance (JPA). Elle apporte un ORM (Object Relationnal Mapping) qui va permettre de faire
le lien entre le monde relationnel des bases de données et le monde de la programmation orientée objet,
elle propose également une manière d'écrire des requêtes ainsi qu'une représentation Objet des classes
relationnelles, les entités. Hibernate se rend compatible avec cette norme, il était déjà bien présent sur le
marché, car il est Open Source et industrialisable ce qui a séduit de nombreuses entreprises. Les
développeurs JAVA avaient à leur disposition l'implémentation JPA fournie par JEE, ou bien utiliser
Hibernate.
De nouveaux besoins sont apparus, pour y répondre plusieurs façons de stocker les objets ont vu le jour,
le noSQL, les bases de données graphes, les bases de données orientées document, clé valeurs, etc..
Les développeurs JAVA ont à leur disposition des API propres à chaque base de données. Ces API sont
de bas niveau, et sont donc spécifiques à chaque type de Base de données, on a alors du code
dépendant de la base de données.
En 2010, Rod Johnson (créateur du projet SpringFramework) et Émile Eifrem ont mis en place Spring Framework lors de la conférence SpringOne 2010. Ce projet apporte une couche d'abstraction et permet d'unifier les différentes bases de données. Il apporte également une simplification pour la manipulation des objets. Il est également compatible avec JPA. Ainsi, avec Spring Data on peut utiliser des bases de données relationnelles ou noSQL. Durant la formation nous avons vu Hibernate et Spring data pour du relationnel. 
