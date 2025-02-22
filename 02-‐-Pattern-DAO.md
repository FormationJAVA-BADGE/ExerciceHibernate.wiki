Les design patterns sont des solutions standard aux problèmes récurrents
de conception logicielle. Ils permettent d'améliorer la maintenabilité,
la réutilisabilité et la structure du code.

Le concept de design patterns a été popularisé par le Gang of Four
(GoF), un groupe de quatre auteurs (Erich Gamma, Richard Helm, Ralph
Johnson, et John Vlissides) qui ont classifié les patterns en trois
catégories :

-   Créationnels : Gestion de la création d'objets.

-   Structurels : Organisation des classes et objets.

-   Structurels : Organisation des classes et objets.

-   Comportementaux : Interaction et responsabilité entre les objets.

Le pattern DAO (Data Access Object) est un pattern structurel, car il
organise les accès à la base de données et sépare la logique métier de
l'accès aux données.Le pattern DAO (Data Access Object) est un modèle de
conception utilisé pour séparer les différentes couches d'une
application. Il permet de séparer les requêtes SQL de la couche de
données de la logique métier de l'application. Cela permet de faciliter
les tests unitaires et de rendre l'application plus facile à maintenir.

Le pattern DAO apporte plusieurs avantages :

-   Séparation des couches : Il isole la logique métier des requêtes
    SQL.

-   Facilité des tests unitaires : Il permet de bouchonner facilement
    les accès aux bases de données.

-   Maintenance simplifiée : Toute modification dans la base de données
    n'affecte pas la logique métier.

-   Réutilisabilité : Les DAO peuvent être réutilisés pour plusieurs
    parties de l'application.

Un objet DAO est responsable de gérer les opérations CRUD (Create, Read,
Update, Delete) sur les données d'une table. Il peut être utilisé pour
exécuter des requêtes SQL pour récupérer les données, ainsi que pour
insérer, mettre à jour et supprimer des données. Il peut également être
utilisé pour gérer les transactions et les connexions à la base de
données.

Exemple :

    public class Utilisateur {
        private int id;
        private String nom;
        private String email;

        // Getters et Setters
        public int getId() { return id; }
        public void setId(int id) { this.id = id; }
        public String getNom() { return nom; }
        public void setNom(String nom) { this.nom = nom; }
        public String getEmail() { return email; }
        public void setEmail(String email) { this.email = email; }
    }

    public interface UtilisateurDAO {
        void ajouter(Utilisateur utilisateur);
        Utilisateur trouverParId(int id);
        List<Utilisateur> listerTous();
        void mettreAJour(Utilisateur utilisateur);
        void supprimer(int id);
    }



    public class UtilisateurDAOImpl implements UtilisateurDAO {
        

        @Override
        public void ajouter(Utilisateur utilisateur) {
            
        }

        ...
    }

## DaoFactory

Une DaoFactory permet de centraliser la création des DAO. Cela suit le
pattern Factory.

    public class DaoFactory {
        
        public static UtilisateurDAO getUtilisateurDAO() {return new UtilisateurDAOImpl();}
    }
