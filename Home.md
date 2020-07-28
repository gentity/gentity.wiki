# Introduction

Welcome to Gentity, a code generator that produces JPA entity classes from the database model files of [MySQL Workbench](https://www.mysql.com/products/workbench/) and [DbSchema](https://www.dbschema.com/).  A common approach to developing larger database applications is to design the database first, and then create the entities classes, writing them by hand. Writing these entities classes can be tedious and, in some cases, even challenging. It's also error prone, because it is quite easy produce illegal mappings, which can cause elusive bugs that are hard to find.

Gentity completely removes the need to write database entity classes. For the most common cases, a database model holds the information required to create database entities directly from a table structure, so all you'll need is to store your database model file in your project, and configure the gentity Maven plugin to run in your build.

# Workflow

Die idea: Everything follows the database model, both the actual database table schema as well as the JPA entity classes that map to that schema. So in essence, the neat diagrams you draw in data modelling tools like MySQL Workbench or DbSchema not only determine how your database looks like, but also the JPA entities that your code uses to access the database. 

Modelling tools offer multiple ways of getting your model to your database (create actual tables, columns, etc), it is not handled by Gentity. The most common are:
 - Create SQL DDL scripts (CREATE/ALTER TABLE and friends)
 - Apply the model directly to the database

We recommend the former, because you can build these these scripts into your sever application to automate database upgrades using tools like [Flyway](https://flywaydb.org/).

However, to create entity classes with Gentity, you don't need a database. This allows you to generate JPA entity classes at build time, where databases are typically unavailable. We recommend that you integrate gentity into your build process to generate the JPA entities, and to never check them into version control (but your database model should be kept in version control). This way, your entities are always up to date with your database model.

To generate entities, Gentity relies on two sources:
 - The database model (currently DbSchema *.dbs and MySQL Workbench *.mwb files)
 - A gentity file (optional)

The former forms the central source of truth for gentity when building the JPA entities. In most cases, the database model is sufficient for gentity to determine what to do. For instance, tables with a primary key are mapped as entities, tables without them become element collections or join tables.
 
However, sometimes database models don't contain enough information to generate the desired mapping. For instance, if you model persons, teachers and studends, you'll want them mapped in an entity class hierarchy (both teachers and students inherit from person). One way to model this in a database is to use three separate tables with foreign keys relations. However, foreign key relations are also used for modelling element collections, so without more information, gentity cannot tell which one is desired. For these cases, the gentity file is used to override the default and specify what gentity is supposed to do (like specifying an inheritance hierarchy).

Before we go into too much detail, let's look at some examples to see how gentity actually generates code.


# Simple Addressbook

For an address book using a single table for storing all the fields of an `Entry`, mapping a table is straight-formward. Each column simply becomes a mapped field of the entity, and the primary key is mapped as `@Id` mapped field. Gentity also generates property accessor methods and a builder for each entity class.

For a database model like this ...

![Simple Address Book Model](https://github.com/gentity/gentity/wiki/images/demo-addressbook-1.png )

...Gentity generates this entity class: 

```java
@Entity
@Table(name = "ENTRY")
public class Entry implements Serializable {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID")
    protected Integer id;
    @Column(name = "FIRST_NAME", length = 100, nullable = false)
    protected String firstName;
    @Column(name = "LAST_NAME", length = 100)
    protected String lastName;
    @Column(name = "PHONE_NUMBER", length = 20)
    protected String phoneNumber;
    @Column(name = "STREET", length = 100)
    protected String street;
    @Column(name = "CITY", length = 50)
    protected String city;

    // ... accessor methods and builder not shown here
}
```

Note that field lengths and nullability are written as well, so that entities can be validated by the ORM before writing them to the database. Also, these will always be synchronized with your model when you integrate gentity into your build process. 

Accessor methods and builders are generated as well, so that you can simply write:

```java
Entry e = Entry.build()
    .firstName("John")
    .lastName("Doe")
    .street("2 Main Rd.")
    .city("Redville")
    .build();

String name = e.getFirstName();
e.setFirstName("Jane");
```

# Address book with multiple phone numbers

Let's consider a more complex address book with entries holding lists of phone numbers, with a table for entries, and one for phone numbers. The phone number table has a foreign key to the entry table, linking each phone number to the entry it belongs to. 

For this setup, the mapping is also very simple and straight-forward: Again, for each table, gentity generates a class (`Entry` and `PhoneNumber`). However, because the `PHONE_NUMBER` table does not have a primary key, but instead a single foreign key pointing to a table mapped to an entity class (`ENTRY`), gentity interprets it as a collection table.

So for a database model like this ...

![Address Book Model](https://github.com/gentity/gentity/wiki/images/demo-addressbook-2.png )

...Gentity generates an entity class and an embeddable class. The `Entry` now looks like this: 

```java
@Entity
@Table(name = "ENTRY")
public class Entry implements Serializable
{

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID")
    protected Integer id;
    @Column(name = "FIRST_NAME", length = 100, nullable = false)
    protected String firstName;
    @Column(name = "LAST_NAME", length = 100)
    protected String lastName;
    @Column(name = "STREET", length = 100)
    protected String street;
    @Column(name = "CITY", length = 50)
    protected String city;

    // Note the list of phone numbers
    @ElementCollection
    @CollectionTable(name = "PHONE_NUMBER", joinColumns = {
        @JoinColumn(name = "ENTRY_ID", referencedColumnName = "ID")
    })
    protected List<PhoneNumber> phoneNumber = new ArrayList();
    // ... accessors and builder not shown here
}
```

...while the new `PhoneNumber` embeddable is generated like so:

```java
@Embeddable
public class PhoneNumber implements Serializable
{

    @Column(name = "PHONE_NUMBER")
    protected Integer phoneNumber;
    @Column(name = "KIND", length = 8, nullable = false)
    protected String kind;
    
    // ... accessors and builder not shown here
}
```


# Further Reading

For further and more in-depth coverage on how to use gentity, checkout the rest of the documentation. You can reach it in the navigation box on the top of the page.