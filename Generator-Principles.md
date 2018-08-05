Gentity is an entity class code generator. As such, it follows well defined rules that specify how model files are translated into code. 

# Source files

Gentity uses two sources for code generation:

* A database modeller file (currently, DbSchema's *.dbs files are supported)
* A gentity-native generator configuration file (*.genconfig).

Database modeller files are centered around designing database schemata. To achieve their goal they deal with SQL structures like tables, columns, foreign keys, column types, etc. However, in general modeller files won't include information about JPA entity mapping. For example, there is no explicit way to define whether an entity relation is unidirectional or bidirectional, because in databases, all relations are unidirectional per se.

To fill the gap, gentity utilizes its own generator configuration files. They allow fine grained control over how gentity translates tables into JPA entity classes, entity relations and embeddables. However, generator configuration files are _optional_: They can either be omitted completely, or only cover a subset of the tables present in the database modeller file. The aim is that users define their database schema in the database modeller, and only specify generation options in the generator configuration file that differ from the default.


# Generator Defaults

This section describes the rules that apply, if nothing is defined in the generator configuration file for a particular database structure. They mainly guide how tables, foreign keys, etc. are translated into JPA entity classes. These rules can be overridden by declarations in the generator configuration files.

Note that JPA has a feature called 'defaulting', which defines default naming conventions for database structures so that mapping annotations on JPA entities can be omitted. The generator defaults described here have nothing to do with JPA defaulting.


## Tables

When gentity parses the database modeller file and after that the generator configuration file, it will classify the tables in the schema into four groups:

* Entity tables: JPA entity classes will be generated for these tables, mapping their structures. They carry the typical `@Entity` and `@Table` annotations.
* Join tables: Tables that model a mapping table between to JPA entities, in JPA declared by the `@JoinTable` annotation. No classes are generated for these tables
* Collection tables: They model elements of collections for a particular entity class. Note that a collection table can only be used with a single entity class. Gentity generates a `@Embeddable` class for each collection table; the referring entity will map it as a field with the `@CollectionTable` annotation.
* Excluded tables: Gentity will not do anything with these tables.

Tables that do not fall into any of these three groups are in error, which causes the generation process to fail.


## Table classification algorithm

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