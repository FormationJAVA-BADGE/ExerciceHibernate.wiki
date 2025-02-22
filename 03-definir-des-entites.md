Une classe JAVA correspond à une table en base de données. Le nom de la
classe sera le nom de la table avec la première lettre en minuscule.
Ceci est configurable directement dans la classe. Il s'agit d'une couche
d'abstraction l'idée est donc que tout se configure et se manipule
depuis les classes JAVA. Pour qu'un objet soit traité par les outils JPA
(Hibernate, EclipseLink etc..), il doit être de type Entite. On
reconnaît le concept entité du monde des bases de données, modèle entité
relation par exemple. Une entité est une classe annotée *\@Entity*, qui
contient seulement des attributs et leurs accesseurs (Setters/getters).
C'est ce qu'il y a de plus proche d'une table dans le domaine des bases
de données. En effet, il faut garder à l'esprit qu'une table ne fait
rien d'autre que stocker des données, son équivalent en JAVA ne fait
rien de plus que de stocker les valeurs d'un attribut, il n'y a donc pas
de comportements (méthodes) métiers.

    package fr.epita.repository;

    import jakarta.persistance

    @Entity
    public class MonEntite {
     
     private String monattribut;
     
     ///Getters & setters
     
    }

Durant la formation nous avons préféré utiliser le package
*jakarta.persistance*. Pour avoir accès à ce package, il faut ajouter la
dépendance *Maven* vers *Hibernate* ou *Spring-data*. Vous trouverez le
lien de la dépendance ici :
https://hibernate.org/orm/documentation/getting-started/

Les tables comportent généralement une clé primaire, il faut donc
*traduire* cette notion en Java. Jpa propose l'annotation *\@Id*. Cette
annotation est souvent accompagnée par une stratégie de génération de la
valeur de cette clé. Cela se définit par l'annotation *\@GeneratedValue*

    @Entity
    public class MonEntite {
      @Id
      @GeneratedValue(strategy = GenerationType.IDENTITY)​
     private long maClePrimaire;
     
     ///Getters & setters
     
    }
