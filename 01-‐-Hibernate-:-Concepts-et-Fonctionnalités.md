Hibernate est un framework open-source qui simplifie la gestion de la persistance des objets Java dans une base de données relationnelle. Il offre une couche d'abstraction entre les objets Java et les tables, permettant d’effectuer des opérations CRUD (créer, lire, mettre à jour, supprimer) sans écrire de code SQL manuellement. Compatible avec JPA (Java Persistence API), Hibernate est une solution populaire pour gérer la persistance dans les applications Java.

L’histoire de Hibernate remonte à 2001, lorsque Gavin King, un développeur Java expérimenté, a cherché à créer une alternative plus simple et performante aux solutions comme JDBC. La première version, publiée en 2002, a rapidement conquis la communauté Java.

Pour utiliser Hibernate avec Maven, il suffit d’ajouter la dépendance dans le fichier pom.xml et de configurer la base de données via le fichier hibernate.cfg.xml. Avec l’intégration de JPA, il est possible d’ajouter une autre dépendance pour bénéficier de ses annotations standards.

L’accès à la base de données se fait à travers une Session, obtenue via une SessionFactory, une fabrique d’instances conforme au design pattern Factory. La SessionFactory se configure avec le fichier hibernate.cfg.xml ou hibernate.properties pour Hibernate 6. Une fois la Session créée, elle permet d’exécuter des opérations CRUD via des méthodes telles que save(), update() ou delete().

Une \emph{SessionFactory} maintient les entités, leurs attributs, les relations et tout le mapping vers la base de données. Il doit exister qu'une seule instance de _SessionFactory_ dans tout le programme.

Une _Session_ représente la persistance elle-même. Elle doit donc être ouverte avant chaque requête et fermée après la fin de la requête.

Avec Hibernate, les tables sont représentées par des classes Java, et leur mapping se fait par des annotations JPA, définissant les colonnes et les relations (ex. @Entity, @Table, @OneToMany). Cela permet de manipuler les données sous forme d'objets plutôt que par du SQL brut.

Pour les requêtes complexes, plusieurs approches sont possibles :

Les méthodes CRUD standard de la classe Session (simples et directes).
Les requêtes en HQL (Hibernate Query Language), une version orientée objet de SQL.
L’API Criteria, idéale pour construire dynamiquement des requêtes complexes.
Enfin, Hibernate offre de nombreuses fonctionnalités avancées telles que la gestion des transactions, du cache, et de la persistance par lots, contribuant ainsi à optimiser les performances tout en simplifiant le développement d’applications Java professionnelles. Nous allons utiliser le Design Pattern DAO pour mettre en place les requêtes vers la base de données.
