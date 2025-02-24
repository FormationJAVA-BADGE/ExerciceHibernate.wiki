## Gestion de la SessionFactory et des Sessions en Hibernate

### Qu'est-ce que la SessionFactory ?

La `SessionFactory` est un objet central dans Hibernate qui représente
la fabrique de sessions. Elle est responsable de la gestion des
connexions à la base de données et de la configuration d'Hibernate.

Il est essentiel de ne créer qu'une seule instance de `SessionFactory`
dans toute l'application car :

-   Elle est coûteuse en ressources : la création de multiples instances
    entraînerait une surcharge inutile.

-   Elle est conçue pour être partagée et utilisée en toute sécurité
    dans un environnement multi-thread.

-   Elle gère le cache des métadonnées et optimise les performances des
    interactions avec la base de données.

La `SessionFactory` est généralement initialisée une seule fois lors du
démarrage de l'application et utilisée tout au long du cycle de vie du
programme.

### Qu'est-ce qu'une Session ?

Une `Session` est un objet Hibernate qui représente une connexion unique
avec la base de données. Elle est utilisée pour exécuter des opérations
comme l'insertion, la mise à jour, la suppression et la récupération des
objets persistants.

Les sessions sont des objets légers et à courte durée de vie.
Contrairement à la `SessionFactory`, une nouvelle session doit être
créée chaque fois qu'une interaction avec la base de données est
requise. Une session doit être ouverte avant toute opération et fermée
après utilisation afin d'éviter les fuites de connexion.

### Les Transactions et les propriétés ACID

Une transaction est un ensemble d'opérations exécutées de manière
atomique sur une base de données. Hibernate suit les principes des
transactions ACID :

-   **Atomicité** : Une transaction est soit entièrement exécutée, soit
    totalement annulée.

-   **Cohérence** : La base de données reste dans un état valide avant
    et après la transaction.

-   **Isolation** : Les transactions concurrentes n'affectent pas les
    autres transactions en cours.

-   **Durabilité** : Une fois validée, une transaction est permanente,
    même en cas de panne.

Hibernate fournit des outils pour gérer les transactions de manière
sécurisée et performante.

### Chargement de la SessionFactory avec Hibernate 5

Avec Hibernate 5, la configuration repose généralement sur un fichier
XML (`hibernate.cfg.xml`) et l'utilisation de la classe `Configuration`
pour construire la `SessionFactory`.

``` {.java language="Java" caption="Configuration de Hibernate 5"}
import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;

public class DAOFactory {
    private static final SessionFactory sessionFactory = buildSessionFactory();

    private static SessionFactory buildSessionFactory() {
        try {
            return new Configuration().configure("hibernate.cfg.xml").buildSessionFactory();
        } catch (Throwable ex) {
            throw new ExceptionInInitializerError(ex);
        }
    }

    public static SessionFactory getSessionFactory() {
        return sessionFactory;
    }
}
```

### Chargement de la SessionFactory avec Hibernate 6

Avec Hibernate 6, la configuration privilégie les fichiers
`hibernate.properties` et l'utilisation de `MetadataSources` avec un
`ServiceRegistry`.

``` {.java language="Java" caption="Configuration de Hibernate 6"}
import org.hibernate.SessionFactory;
import org.hibernate.boot.MetadataSources;
import org.hibernate.boot.registry.StandardServiceRegistry;
import org.hibernate.boot.registry.StandardServiceRegistryBuilder;

public class DAOFactory {
    private static final SessionFactory sessionFactory = buildSessionFactory();

    private static SessionFactory buildSessionFactory() {
        StandardServiceRegistry registry = new StandardServiceRegistryBuilder()
            .configure("hibernate.properties")
            .build();
        return new MetadataSources(registry).buildMetadata().buildSessionFactory();
    }

    public static SessionFactory getSessionFactory() {
        return sessionFactory;
    }
}
```

### Utilisation des Sessions pour les requêtes Hibernate

#### Insertion avec Hibernate 5

``` {.java language="Java" caption="Exécution d'une requête avec Hibernate 5"}
import org.hibernate.Session;
import org.hibernate.Transaction;

public class UserDAO {
    public void saveUser(User user) {
        Transaction transaction = null;
        try (Session session = DAOFactory.getSessionFactory().openSession()) {
            transaction = session.beginTransaction();
            session.save(user);
            transaction.commit();
        } catch (Exception e) {
            if (transaction != null) transaction.rollback();
            e.printStackTrace();
        }
    }
}
```

#### Insertion avec Hibernate 6

Avec Hibernate 6, l'approche recommandée est d'utiliser la méthode
`inTransaction` pour exécuter une transaction de manière fluide et
sécurisée.

``` {.java language="Java" caption="Exécution d'une requête avec Hibernate 6"}
import org.hibernate.SessionFactory;

public class UserDAO {
    public void saveUser(User user) {
        DAOFactory.getSessionFactory().inTransaction(session -> {
            session.persist(user);
        });
    }
}
```

Dans cet exemple, Hibernate 6 simplifie la gestion des transactions en
encapsulant automatiquement le démarrage et la validation de la
transaction avec `inTransaction`, réduisant ainsi le risque d'erreur et
rendant le code plus lisible et maintenable. On comprend qu'on fait la
requête dans une transaction rien qu'en lisant le code.

#### Récupération avec Hibernate 5

``` {.java language="Java" caption="Recherche d'un utilisateur avec Hibernate 5"}
import org.hibernate.Session;

public class UserDAO {
    public User findUserById(Long id) {
        try (Session session = DAOFactory.getSessionFactory().openSession()) {
            return session.get(User.class, id);
        }
    }
}
```

#### Récupération avec Hibernate 6

``` {.java language="Java" caption="Recherche d'un utilisateur avec Hibernate 6"}
import org.hibernate.SessionFactory;

public class UserDAO {
    public User findUserById(Long id) {
        return DAOFactory.getSessionFactory().fromTransaction(session -> 
            session.find(User.class, id));
    }
}
```

Dans ces exemples, Hibernate 6 utilise la méthode `fromTransaction` pour
gérer automatiquement la session et la transaction, rendant le code plus
sûr et plus concis.

### Mise à jour d'un objet avec Hibernate

#### Mise à jour avec Hibernate 5

``` {.java language="Java" caption="Mise à jour d'un utilisateur avec Hibernate 5"}
import org.hibernate.Session;
import org.hibernate.Transaction;

public class UserDAO {
    public void updateUser(User user) {
        Transaction transaction = null;
        try (Session session = DAOFactory.getSessionFactory().openSession()) {
            transaction = session.beginTransaction();
            session.update(user);
            transaction.commit();
        } catch (Exception e) {
            if (transaction != null) transaction.rollback();
            e.printStackTrace();
        }
    }
}
```

#### Mise à jour avec Hibernate 6

``` {.java language="Java" caption="Mise à jour d'un utilisateur avec Hibernate 6"}
import org.hibernate.SessionFactory;

public class UserDAO {
    public void updateUser(User user) {
        DAOFactory.getSessionFactory().inTransaction(session -> {
            session.merge(user);
        });
    }
}
```

### Suppression d'un objet avec Hibernate

#### Suppression avec Hibernate 5

``` {.java language="Java" caption="Suppression d'un utilisateur avec Hibernate 5"}
import org.hibernate.Session;
import org.hibernate.Transaction;

public class UserDAO {
    public void deleteUser(User user) {
        Transaction transaction = null;
        try (Session session = DAOFactory.getSessionFactory().openSession()) {
            transaction = session.beginTransaction();
            session.delete(user);
            transaction.commit();
        } catch (Exception e) {
            if (transaction != null) transaction.rollback();
            e.printStackTrace();
        }
    }
}
```

#### Suppression avec Hibernate 6

``` {.java language="Java" caption="Suppression d'un utilisateur avec Hibernate 6"}
import org.hibernate.SessionFactory;

public class UserDAO {
    public void deleteUser(User user) {
        DAOFactory.getSessionFactory().inTransaction(session -> {
            session.remove(user);
        });
    }
}
```

Ces méthodes permettent de modifier et supprimer des objets en base de
données en utilisant les API spécifiques à chaque version d'Hibernate.
