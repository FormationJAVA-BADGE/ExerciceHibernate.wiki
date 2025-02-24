Pour effectuer des jointures entre les tables avec JPA cela revient à
mettre en relation des classes entre elles. Pour ce faire on va mettre
une classe en tant qu'attribut dans une autre.

::: example
    @Entity
    public class Devis {
      @Id
         @GeneratedValue(strategy = GenerationType.IDENTITY)​
         private long idDevis;
         private Client c;
         //Getters & Setters
    }
:::

Ici, la classe *Devis* est en relation avec la classe *Client*. Il reste
à préciser le type de relation. JPA propose plusieurs types de relation.

-   \@OneToOne

-   \@OneToMany

-   \@ManyToOne

-   \@ManyToMany

<figure id="fig:hbSlide18">
<p><img src="resource/images/HibernateSlide18.png" alt="image" /> <span
id="fig:hbSlide18" data-label="fig:hbSlide18"></span></p>
</figure>

Un livre à un seul résumé, un résumé résume qu'un seul livre.

::: example
    @Entity
    public class Livre {
      @Id
         @GeneratedValue(strategy = GenerationType.IDENTITY)​
         private long idDevis;
         
          @OneToOne
          private Resume r;
         //Getters & Setters
    }
:::

La lecture de cette annotation est : \@One(livre)ToOne(Resume), le *One*
à gauche du *To* correspond à la classe, ici *Livre*, et la partie à
droite corresponds à l'attribut, ici *Resume r*.

Lorsque Hibernate va voir cette annotation, il va ajouter l'identifiant
d'un résumé dans la table Livre, c'est bien Hibernate qui fait ça tout
seul, Le développeur ne s'occupe pas de la base de données, il reste sur
du Java.

<figure id="fig:hbSlide19">
<p><img src="resource/images/HibernateSlide19.png" alt="image" /> <span
id="fig:hbSlide19" data-label="fig:hbSlide19"></span></p>
</figure>

Une ville contient plusieurs rues. Une rue appartient à une seule ville,
car il y a l'attribut *geopoint (latitude et longitude*. Hibernate va
générer une table supplémentaire dédiée à l'association. le développeur
ne s'occupe pas de cette table c'est Hibernate qui se charge de
représenter en base de données ce que le développeur écrit en JAVA.

<figure id="fig:hbSlide20">
<p><img src="resource/images/HibernateSlide20.png" alt="image" /> <span
id="fig:hbSlide20" data-label="fig:hbSlide20"></span></p>
</figure>

L'association \@ManyToMany est un peu particulière, elle demande une
propriété supplémentaire *mappedBy*

<figure id="fig:hbSlide22">
<p><img src="resource/images/HibernateSlide22.png" alt="image" /> <span
id="fig:hbSlide22" data-label="fig:hbSlide22"></span></p>
</figure>

#### Relation bidirectionnelle

lorsqu'il y a une relation entre deux entités cela permet d'avoir des
informations de l'une depuis l'autre. Par exemple depuis un Devis je
peux retrouver le client. Il y a donc un sens pour retrouver les
informations, du devis vers le client. Maintenant il est peut-être
souhaitable de récupérer également le devis depuis un client. Supposons
que, lorsque l'on sélectionne un client, il y ait un menu *Voir la liste
des devis*, ainsi la relation est bidirectionnelle, depuis un Devis je
peux récupérer un client et depuis un client je peux récupérer un devis.
Dans ce cas l'entité *Client* doit comporter une attribut *Devis* et
l'entité *Devis* doit comporter un attribut *Client*. Dans ce cas il
faut utiliser la propriété *mappedBy*. Pour plus d'information, vous
pouvez visiter ce site
http://blog.paumard.org/cours/jpa/chap03-entite-relation.html

## Chargement des entités

Le chargement EAGER et LAZY en JPA (Java Persistence API) sont deux
modes différents pour charger les objets liés dans une base de données
relationnelle.

Le chargement EAGER signifie que les objets liés sont chargés
automatiquement lorsque l'objet principal est chargé à partir de la base
de données. Cela signifie que si vous avez une entité \"Client\" avec
une relation de type \"One-to-Many\" avec l'entité \"Commande\", toutes
les commandes associées au client seront chargées automatiquement
lorsque vous chargez le client à partir de la base de données. Cela peut
entraîner un nombre important de requêtes supplémentaires à la base de
données et un impact sur les performances, mais vous avez toujours accès
à toutes les données liées dans votre objet métier sans avoir à les
charger manuellement.

Le chargement LAZY signifie que les objets liés ne sont pas chargés
automatiquement lorsque l'objet principal est chargé à partir de la base
de données. Au lieu de cela, les objets liés ne sont chargés que
lorsqu'ils sont explicitement demandés ou accédés pour la première fois.
Cela peut économiser des ressources et améliorer les performances, car
moins de données sont chargées à partir de la base de données lorsque
l'objet principal est chargé.

Cependant, le chargement LAZY peut également causer des problèmes
lorsque vous avez besoin d'accéder à des données liées et que celles-ci
n'ont pas encore été chargées. Dans ce cas, une exception
\"LazyInitializationException\" peut survenir si vous n'avez pas pris
les mesures appropriées pour gérer ce scénario.

Pour récupérer une association LAZY en utilisant Hibernate, vous pouvez
utiliser l'une des approches suivantes:

-   JOIN FETCH: cette approche consiste à utiliser la méthode fetchJoin
    de l'interface Query pour forcer le chargement immédiat de
    l'association LAZY. Par exemple, si vous avez une entité
    \"Customer\" avec une relation \"One-to-Many\" avec l'entité
    \"Order\", vous pouvez charger les commandes associées en même temps
    que le client en utilisant la requête suivante:

    ``` {.JAVA language="JAVA"}
    session.createQuery("SELECT c FROM Customer c LEFT JOIN FETCH c.orders").list();
    ```

-   Initialiser manuellement: vous pouvez initialiser manuellement
    l'association LAZY en utilisant la méthode \"Hibernate.initialize
    ()\" de la classe Hibernate. Par exemple, pour charger les commandes
    associées à un client, vous pouvez utiliser la syntaxe suivante:

                Hibernate.initialize(customer.getOrders());

Nous verrons ces deux approches dans la section
[\[erp-hb\]](#erp-hb){reference-type="ref" reference="erp-hb"}

## Notion de cascade

La notion de cascade en JPA (Java Persistence API) fait référence à la
façon dont les opérations de persistence (enregistrement, mise à jour,
suppression) sont propagées à partir d'une entité parente vers ses
entités enfants associées.

En utilisant l'annotation \@OneToMany, \@ManyToMany, ou \@OneToOne, vous
pouvez définir la stratégie de cascade à utiliser pour les opérations de
persistence. Les valeurs possibles incluent :

-   CascadeType.PERSIST : Les opérations de persistance sont propagées à
    partir de l'entité parente vers les entités enfants associées.

-   CascadeType.MERGE : Les opérations de fusion sont propagées à partir
    de l'entité parente vers les entités enfants associées.
    CascadeType.REMOVE : Les opérations de suppression sont propagées à
    partir de l'entité parente vers les entités enfants associées.

-   Cela signifie que lorsque vous effectuez une opération de
    persistence sur une entité parente (par exemple en appelant persist
    ou merge sur un EntityManager), JPA s'occupera automatiquement des
    opérations de persistence sur les entités enfants associées en
    fonction de la stratégie de cascade définie.
