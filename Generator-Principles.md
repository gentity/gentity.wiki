Gentity is an entity class code generator. As such, it follows well defined rules that specify how model files are translated into code. 

# Source files

Gentity uses two sources for code generation:

* A database modeller file (currently, DbSchema's *.dbs files are supported)
* A gentity-native generator configuration file (*.genconfig).

Database modeller files are centered around designing database schemata. To achieve their goal they deal with SQL structures like tables, columns, foreign keys, column types, etc. However, in general modeller files won't include information about these structures should be mapped to JPA entity classes. For example, there is no explicit way to define whether an entity relation is unidirectional or bidirectional, because in databases, all relations are unidirectional per se.

To fill the gap, gentity utilizes its own generator configuration files. They allow fine grained control over how gentity translates tables into JPA entity classes, entity relations and embeddables. However, generator configuration files are _optional_: They can either be omitted completely, or only cover a subset of the tables present in the database modeller file. The aim is that users define their database schema in the database modeller, and only specify generation options in the generator configuration file that differ from the default.


# Generator Data Model Generation

This section describes the rules that apply, if nothing is defined in the generator configuration file for a particular database structure. They mainly guide how tables, foreign keys, etc. are translated into JPA entity classes. These rules can be overridden by declarations in the generator configuration files.

Note that JPA has a feature called 'defaulting', which defines default naming conventions for database structures so that mapping annotations on JPA entities can be omitted. The generator defaults described here have nothing to do with JPA defaulting.


## Table Classification

When gentity parses the database modeller file and after that the generator configuration file, it will classify the tables in the schema into four groups:

* Entity tables: JPA entity classes will be generated for these tables, mapping their structures. They carry the typical `@Entity` and `@Table` annotations.
* Join tables: Tables that model a mapping table between to JPA entities, in JPA declared by the `@JoinTable` annotation. No classes are generated for these tables
* Collection tables: They model elements of collections for a particular entity class. Note that a collection table can only be used with a single entity class. Gentity generates a `@Embeddable` class for each collection table; the referring entity will map it as a field with the `@CollectionTable` annotation.
* Excluded tables: Gentity will not do anything with these tables.

Tables that do not fall into any of these three groups are in error, which causes the generation process to fail.

## Table Classification Patterns

Tables are default-classified by examining the database schema model's structures, like tables, columns, and foreign keys, and recognizing patterns.

### Entity Table

Tables with a primary key column are mapped as JPA `@Entity` classes. The illustration below shows the outline of such a table. Ordinary columns are mapped as fields; foreign key columns are mapped as relations to other entities (see below).

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/entity-table.png)


### Collection Table

Tables _without a primary key_ that have a _single foreign key_ referring to an entity table are mapped as collection tables. The resulting mapping adds a collection-valued `@ElementCollection` field to the entity, and an `@Embeddable` class holding the collection table's ordinary columns.

In the example below, `person` is mapped as entity, and `phonenumber` is mapped as embeddable. The arrow indicates the foreign key relation between the two tables, which is required for this kind of mapping.

![entity table pattern](https://raw.githubusercontent.com/gentity/gentity/master/documentation/images/classification/collection-table.png)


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


## Table Classification Algorithm

Table declarations in the mapping configuration file will map a table directly to one of the table groups mentioned above. The algorithm below is designed to provide sensible defaults for tables that are not covered in a declaration.

```
FOR (t IN tables) {
   IF (t has declaration in mapping configuration file) {
      classify according to declaration
   } ELSE IF (t has primary key) {
      classify as entity table
   } ELSE IF (t has foreign keys) {
      IF(t has exactly two foreign keys 
         AND all columns of t are covered by these foreign keys) {
         classify as join table with:
         -  first foreign key represents owning entity side
         -  second foreign key represents non-owning side
      } ELSE {
         classify as collection table with
         -  first foreign key is reference to parent entity
      }
   } ELSE {
      report table as non-classifiable 
      (user must declare what to do with it in mapping config file)
   }
}
```

After the classification, the resulting table configuration is validated. The following pseudo-code describes the validation algorithm:

```
FOR (t IN join tables AND collection tables) {
   VALIDATE THAT all foreign keys refer to tables that are classified as entity table
}
```

## Relations

This section defines the rules that gentity follows to generate mappings for entity relations. For more detail on the subject, see the JPA 2.2 spec, section 2.9 (Entity Relationships).

Like tables, JPA entities can have relations to another. But while table relations are always bidirectional and have clear roles (child table and parent table), things are not as simple in JPA entity relations.

Two entities, each backed by a database table, can either have a direct relation (`@ManyToOne`/`@OneToMany`, `@OneToOne`), or an indirect relation via a join table (`@ManyToMany`). The decision if a relation is direct or indirect, has already been made in the table classification step, because indirect relations always require a join table. Therefore, all join tables represent a `@ManyToMany` JPA relation. To decide the kind of a direct relation, further rules are required.

JPA entity relations are defined to have an _owning side_ and a _inverse side_ (also called _non-owning side_). Gentity will ways generate code for the owning side in the respective entity class (a field refering to the non-owning side's entity). If the relation is bidirectional, gentity will also generate a field for the inverse side.

If not declared otherwise, entity relations generated by gentity are by default unidirectional. The owning and inverse sides are quite clear for direct relations (one-to-one or many-to-one) - they are derived directly from the table relation (the child table becomes the owning side). For many-to-many relations, the owning side is defined by the first foreign key in the join table, as listed in the database modeller file, unless declared otherwise in the generator configuration file.