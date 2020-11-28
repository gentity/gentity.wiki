Gentity is an entity class code generator. As such, it follows well defined rules that specify how model files are translated into code. 

# Source files

Gentity uses two sources for code generation:

* A database modeller file (currently, DbSchema's *.dbs files are supported)
* A gentity-native generator configuration file that we call a _gentity file_ (*.genconfig).

Database modeller files are centered around designing database schemata. To achieve their goal they deal with SQL structures like tables, columns, foreign keys, column types, etc. However, in general modeller files won't include information about how these structures should be mapped to JPA entity classes. For example, there is no explicit way to define whether an entity relation is unidirectional or bidirectional, because in databases, all relations are unidirectional per se.

To fill the gap, gentity utilizes its own generator configuration files ('gentity file'). They allow fine grained control over how gentity translates tables into JPA entity classes, entity relations and embeddables. However, gentity files are _optional_: They can either be omitted completely, or only cover a subset of the tables present in the database modeller file. The aim is that users define their database schema in the database modeller, and only specify generation options in the generator configuration file that differ from the default.

For a description of gentity files, see the section [The Gentity File](Gentity-File).


# Data Model Generation

This section describes the rules that apply, if nothing is defined in the gentity file for a particular database structure. They mainly guide how tables, foreign keys, etc. are translated into JPA entity classes. These rules can be overridden by declarations in the gentity file.

Note that JPA has a feature called 'defaulting', which defines default naming conventions for database structures so that mapping annotations on JPA entities can be omitted. The generator defaults described here have nothing to do with JPA defaulting.


## Table Classification

When gentity parses the database modeller file and after that the generator configuration file, it will classify the tables in the schema into four groups:

* Entity tables: JPA entity classes will be generated for these tables, mapping their structures. They carry the typical `@Entity` and `@Table` annotations.
* Join tables: Tables that model a mapping table between to JPA entities, in JPA declared by the `@JoinTable` annotation. No classes are generated for these tables
* Collection tables: They model elements of collections for a particular entity class. Note that a collection table can only be used with a single entity class. If a collection table has multiple data columns, gentity generates a `@Embeddable` class for the collection table, otherwise the element is mapped by a basic type. The referring entity will map the element collection as a field with the `@ElementCollection`/`@CollectionTable` annotations.
* Excluded tables: Gentity will not do anything with these tables.

Tables that do not fall into any of these three groups are in error, which causes the generation process to fail.



## Table Classification Patterns

Tables are default-classified by examining the database schema model's structures, like tables, columns, and foreign keys. Patterns trigger code generation for entity classes, fields and relations. While ordinary column mappings are rather straight forward, one might want read the section on [Entity Relationships](#entity-relationships) before proceeding.

### Entity Table

Tables with a primary key column are mapped as JPA `@Entity` classes. The illustration below shows the outline of such a table. Primary key column(s) are mapped as `@Id` fields, ordinary columns are mapped as regular fields and foreign key columns are mapped as relations to other entities (see below).

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/entity-table.png)


### Entity table relations mapped as one-to-many

When an entity table contains a foreign keys that refers to another entity tables's primary key column(s), both mapped entities are connected via a `@OneToMany`/`@ManyToOne` relationship. The foreign key must be _non-unique_.  The entity table which is the child table (the one with the foreign key column) is mapped as the _owning side_ of the relationship.

The example below shows a company that has mutliple employees (persons).

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/one-to-many.png)


### Entity table relations mapped as one-to-one

Entity tables that match the other critera for a one-to-many relationship (see above) but have a `UNIQUE` contstraint on the child table's foreign key are mapped as `@OneToOne`. Like in the one-to-many relationship, the child entity table is mapped as the owning side.

In the example below, each person can only have one desk.

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/one-to-one.png)


### Entity table relations mapped as many-to-many (join tables)

A table _only consisting of foreign key columns with exactly two foreign keys_, where _each key refers to an entity table_ is mapped as join table. Join tables bind entities together that form a `@ManyToMany` relationship.

The image below shows entity tables for persons and cards, where each person can drive multiple cars, and each car can be used by multiple persons (classic many-to-many). The `person_car` table is the `@JoinTable`. Out of the two foreign keys, the one with the leftmost foreign key column is mapped as the owning side of the relation.

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/join-table.png)


### Collection Table

Tables _without a primary key_ that have a _foreign key_ referring to an entity table but _don't match the join table pattern_ are mapped as collection tables. 

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/collection-table.png)

The resulting mapping adds a collection-valued `@ElementCollection` field to the entity. If the collection table has only one more column (beside the foreign key), it will be mapped as a collection of basic values (e.g. `List<String>`, `List<Integer>`). Otherwise an `@Embeddable` class holding the collection table's data columns is generated, and the collection will use it as element type.

In the example below, `person` is mapped as entity, and `phonenumber` is mapped as embeddable. The arrow indicates the foreign key relation between the two tables, which is required for this kind of mapping.


### Primary Keys

Gentity maps primary keyes like ordinary columns, with the exception that they're annotated with `@Id`. They are customizable like any other field in the table. See [The Gentity File](Gentity-File) for details on how to customize generated fields. Gentity also supports composite primary keys; support for these is especially important when generating entity associations.

JPA supports generating primary key values via the `@GeneratedValue` annotation and offers the following alternatives:
* identity column (somtimes also known as 'autoincrement')
* sequences
* table-based (not yet supported by Gentity)

Because generation options are mostly definied in the database model via identity columns ('autoincrement') or sequences, Gentity will read these and generate respective mappings for the primary key columns. Table-based generators cannot be read from the database model easily and therefore are currently unsupported. We may add support in the future through customization.

### Entity Equality (`equals()` and `hashCode()`)

`java.lang.Object` defines the `equals()` and `hashCode()` methods. Objects used as elements in collections must implement these correctly. Especially hash based collections like `java.util.HashSet` depend on a correct implementations. For simple cases, the default implementation in `Object` may be enough, but for the general case a correct implementation taylored to the concrete class is necessary. 

JPA entities have special semantics as far as equality and hash code calculation are concerned: Two objects with the same primary key are considered equal, even though their other fields may differ. For hash code calculation this is similar: Objects with the same primary key must yield the same hash code. 

The first conclusion one could come to is to implement `equals()` and `hashCode()` via the primary key fields. This will work if the primay key value is available from the very beginning when the object is constructed. However, database generated primary key values are only available _after_ a new entity was written to the database. When such an entity is added to a collection before that, if effectively breaks the contract of most collections (especially hash based ones wich depend on `hashCode()` to always return the same hash code while the object is an element of the collection). Therefore, such entities can only be added to a collection after they were written to the database. 

To mitigate the generated primary key availability problem outlined above, so-called `business keys` can be used. A business key consists of one or more fields that exist _besides_ the primary key that also allow to uniquely identify the instance. Such fields don't always exist for an entity. Even though business key fields could be used as primary key fields, generated primary keys are used instead because of performance considerations (a generated single integer field performs much better as primary key field than a composite primary key consting of multiple business key fields). While business key fields may be considered a bad choice for the use of a primary key field, such fields are a great for implementing `equals()` and `hashCode()`, because they
* are known when a new entity instance is constructed
* don't change over the lifetime of the instance (constant)
* are unique (of course)


## Entity Relationships

This section gives a brief overview over entity relations and how they are important for gentity's code generation process. For more detail on the subject, see the JPA 2.2 spec, section 2.9 (Entity Relationships).

Like tables, JPA entities can have relations to one another. But while table relations are always bidirectional and have clear roles (child table and parent table), things are not as simple in JPA entity relations.

Two entities, each backed by a database table, can either have a direct relation (`@ManyToOne`/`@OneToMany`, `@OneToOne`) via a foreign key column, or an indirect relation via a join table (`@ManyToMany`).

JPA entity relations are defined to have an _owning side_ and a _inverse side_ (also called _non-owning side_). Gentity will always generate code for the owning side in the respective entity class (a field refering to the non-owning side's entity). If the relation is bidirectional, gentity will also generate a field for the inverse side.

If not declared otherwise, entity relations generated by gentity are unidirectional by default. The owning and inverse sides are quite clear for direct relations (one-to-one or many-to-one) - they are derived directly from the table relation (the child table becomes the owning side). For many-to-many relations, the owning side is defined by the first foreign key in the join table, as listed in the database modeller file, unless declared otherwise in the generator configuration file.
