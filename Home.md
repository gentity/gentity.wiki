# Introduction

Welcome to Gentity, a code generator that produces JPA entity classes from [DbSchema](https://www.dbschema.com/) database model files.  A common approach to developing larger database applications is to design the database first, and then create the entities classes. Traditionally, server developers had to manually write database entities, which a JPA compliant ORM would then instatiate and fill with results of a database query. Writing these entities classes can be tedious and, in some cases, even challenging. It's also error prone, because it is quite easy produce illegal mappings, which can cause elusive bugs that are hard to find.

Gentity completely removes the need to write database entity classes. For the most common cases, a database model holds the information required to create database entities directly from a table structure, so all you'll need is to store your database model file in your project, and configure the gentity Maven plugin to run in your build.

# Simple Addressbook

For an address book using a single table for storing all the fields of an `Entry`, mapping a table is straight-formward. Each column simply becomes a mapped field of the entity, and the primary key is mapped as `@Id` mapped field. Gentity also generates property accessor methods and a builder for each entity class.

For a database model like this ...

![Simple Address Book Model](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/demo-addressbook-1.png )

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

String name = e.getFirstName("John");
e.setFirstName("Jane");
```

# Address book with multiple phone numbers

Let's consider a more complex address book with entries holding lists of phone numbers, with a table for entries, and one for phone numbers. The phone number table has a foreign key to the entry table, linking each phone number to the entry it belongs to. 

For this setup, the mapping is also very simple and straight-forward: Again, for each table, gentity generates a class (`Entry` and `PhoneNumber`). However, because the `PHONE_NUMBER` table does not have a primary key, but instead a single foreign key pointing to a table mapped to an entity class (`ENTRY`), gentity interprets it as a collection table.

So for a database model like this ...

![Address Book Model](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/demo-addressbook-2.png )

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

    // Note the list of phone number entities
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
@Entity
@Table(name = "PHONE_NUMBER")
public class PhoneNumber implements Serializable
{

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