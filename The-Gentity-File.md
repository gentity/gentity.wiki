While default rules for generating JPA entities cover many cases, more often than not users want to customize what is generated. As an overview, here are a couple of things that can be customized:
* fields:
  * name, prefixes, suffixes
* entities:
  * associations (bidirectional, unidirectional, foreign key)
  * inheritance hierarchies

Some features like enum fields or inheritance can only be enabled with a gentity file, because there is no unabiguous way to derive that from a database model.

# Getting started

A gentity file is an XML description on how the generated entities should _differ_ from the default generation rules (see [Generator Principles](Generator-Prinziples)). To use it you'll have to create an 'empty' gentity file first. Call it anything you like, but make sure it ends in `.xml` so you IDE will be able to recognize it as an XML file:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<mappingConfig
    xmlns='https://github.com/gentity/gentity/ns'
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="
        https://github.com/gentity/gentity/ns
        https://raw.githubusercontent.com/gentity/gentity/v0.19/gentity-core/src/main/java/com/github/gentity/core/xsd/genconfig.xsd
    "
>
</mappingConfig>
```

The declarations in the file above ensure that the file is recognized by gentity and that your IDE can pick up it's syntax, so you'll have code completion when you edit it (e.g. [NetBeans](https://www.netbeans.org) supports this quite well). Some IDEs may require additional steps to enable code completion (in IntelliJ IDEA you need to right-click on the link to the XSD file in `schemaLocation` and choose 'Download external resource'). Make sure that the version number in the `schemaLocation` attribute's path is always up to date with the gentity release you are using, so that you can use all of its features. Note that in the examples below, we'll omit the attributes of `<mappingConfig>` for readability.

You'll also have to configure gentity to use the file in the Maven plugin's `<configuration>` section using `<mappingConfigFile>`.

```xml
<plugin>
    <groupId>com.github.gentity</groupId>
    <artifactId>gentity-maven-plugin</artifactId>
    <version>0.25</version>  <!-- replace with newest release version -->
    <executions>
        <execution>
            <goals>
                <goal>generate</goal>
            </goals>
            <configuration>
                <inputDbsFile>my-db-model.dbs</inputDbsFile>

                <!-- use this gentity file for customizing the mapping -->
                <mappingConfigFile>src/main/resources/my-db-model.xml</mappingConfigFile>

            </configuration>
        </execution>
    </executions>
</plugin>
```

After you configured the gentity file, build your project to see if it is using it. The Maven output of the gentity plugin should contain a line saying something like `Gentity file: <your-gentity-file>`.

You now have a gentity file that you can use to customize your generated entities. The following sections will show you the details on what can be customized.


# Customization basics

The gentity file starts with a `<mappingConfig>` root tag, under which all customizations are placed. On that root level, tables are specified for which the default generator rules are overridden. To specify that a specific table is used to generate an entity, specifiy it as `<entityTable>`, like this:

```xml
<mappingConfig ...>
    <entityTable table='EMPLOYEE'/>
</mappingConfig>
```

Note that the declaration above is technically not necessary, because gentity detects automatically which tables it can use to generate entities (see [Generator Principles ](Generator-Principles)). However, the declaration above forms the basis for customizations on that table, as outlined below.


## Make entity implement an interface or extend a class

To make the entity class derived from a table `employee` implement the Java interface `com.acme.Person`, the corresponding gentity file looks like this (we omit the root attributes for readability):

```xml
<mappingConfig ...>
    <entityTable table='EMPLOYEE' implements="com.acme.Person"/>
</mappingConfig>
```

To implement multiple interfaces, specfiy them all, separated by space, like this: 
`implements='com.acme.InterfaceA com.acme.InterfaceB'`

Another case is to make an entity extend a superclass. This is especially useful if you want to specify further JPA annotations in a `@MappedSuperclass`. To make the genereated `Employee` class extend a base class `com.acme.EntityBase`, use this declaration:

```xml
<mappingConfig ...>
    <entityTable table='EMPLOYEE' extends="com.acme.EntityBase"/>
</mappingConfig>
```

Naturally, the `implements` and `extends` attributes can be used both on the same `<entityTable>`.


## Rename fields

To rename the fields of an entity, you refer to them by column name, like this:

```xml
<mappingConfig ...>
    <entityTable table='EMPLOYEE'>
        <field column='NAME1' name='firstName'/>
        <field column='NAME2' name='surname'/>
    </entityTable>
</mappingConfig>	
```


## Enum fields

Since SQL databases don't support enum types in a portable manner, JPA maps them via strings or ordinals. However, the database model cannot indicate whether a string column should be mapped as an enum or simply be a plain `String`, so we need to specifiy this via customization on the respective field.

Consider this enum:
```java
package com.acme;

enum JobState {
   PENDING,
   IN_PROGRESS,
   DONE
}
```

For a table `JOB` with a `STATE` column of `CHAR(12)`, we can map that column to a field of type `JobState` instead of the default `String` like this:

```xml
<mappingConfig ...>
    <entityTable table='JOB'>
        <field column='STATE' enumType='com.acme.JobState'/>
    </entityTable>
</mappingConfig>	
```


# Collections and Associations

Besides customizing basic attributes, gentity files can also customize how collections and entity associations are generated.


## Collection Tables

Like most structures, collection tables are auto-detected by gentity from the table structure. To specify them explicitly, a `<collectionTable>` element must be placed inside an `<entityTable>` referring to the hosting entity class:

```xml
<mappingConfig ...>
    <entityTable table='PERSON'>
        <collectionTable table='PERSON_PHONE'/>
    </entityTable>
</mappingConfig>	
```

The declaration above refers to the tables `PERSON` and `PERSON_PHONE` where the latter must have a foreign key to the former. As it is written there, it doesn't yet customize any aspect of the collection table yet.

By default, gentity uses the first foreign key on a collection table to determine the columns it needs to specify in the generated  `@JoinColumn`. However, in some cases it may be necessary to explicitly specify which foreign key should be used:

```xml
<mappingConfig ...>
    <entityTable table='PERSON'>
        <collectionTable table='PERSON_PHONE' foreignKey='FK_PERSON_PHONE_PERSON'/>
    </entityTable>
</mappingConfig>
```

Gentity will automatically generate an embeddable class if the collection table has more than one data column, and make that class the element type of the collection valued field. Otherwise, no class is generated, but instead the single data column is mapped directly as the collection element.
For both cases, to customize the way gentity handles collection elements, use the `<field>` element inside the `<collectionTable>` declaration. The example below will rename a field in the generated embeddable class and make make it an enum:

```xml
<mappingConfig ...>
    <entityTable table='PERSON'>
        <collectionTable table='PERSON_PHONE'>
             <field column='KIND' name='type' enumType='com.acme.PhoneNumberType'/>
        </collectionTable>
    </entityTable>
</mappingConfig>
```

## Entity Associations

Entity associations in JPA are can be one-to-many, many-to-many or one-to-one. To customize these, they need to be referenced first.

### One-To-One and One-To-Many
One-to-one and One-To-Many associations are specfied on the `<entityTable>` element that represents the child table. Note that the `foreignKey` attribute identifies the association:

```xml
<mappingConfig ...>
    <entityTable table='PERSON'>
        <manyToOne foreignKey='FK_PERSON_TO_COMPANY'/>
        <oneToOne foreignKey='FK_PERSON_TO_DESK'/>
    </entityTable>
</mappingConfig>	
```

Again, the structure above does not yet customize the respective associations, because we haven't specified any customization attributes yet.


### Many-To-Many (a.k.a. join tables)

Beacuse a many-to-many association requires its own table (a join table), this kind of association is specified top-level and not within an `<entityTable`> declaration. To explicitely define a join table use a `<joinTable>` element, like this:

```xml
<mappingConfig ...>
    <!-- assume a table that binds companies to other companies, tracking their trade relations -->
    <joinTable table='TRADE_RELATIONS'>
</mappingConfig>	
```

Because join tables hold references to the owning and inverse side with two foreign keys, we can explicitely assign the owning and inverse sides via the nested `<ownerRelation>` and `<inverseRelation>` elements:

```xml
<mappingConfig ...>
    <joinTable table='TRADE_RELATIONS'>
        <ownerRelation foreignKey='FK_TRADE_RELATIONS_FROM_COMPANY'/>
        <inverseRelation foreignKey='FK_TRADE_RELATIONS_TO_COMPANY'/>
    </joinTable>
</mappingConfig>	
```

Note that specifying only one of `<ownerRelation>` or `<inverseRelation>` will make gentity infer the other automatically by selecting the next foreign key.

### Directionality

One side of an association is considered the owning side, the other the non-owning or inverse side. In most cases, that's the side where we navigate the assiciation from. If tables `A` and `B` are connected via a relation where `B` is the child table holding a foreign key to `A`, the generated entity class `A` will allow to navigate its association to `B`. If `B` also allows to navigate to `A`, the association is _bidirectional_. Otherwise, if `B` holds no reference to to `A`, the assiciation is _unidirectional_.

To set the directionality of an association, it needs to be specified. The `<oneToMany>` and `<manyToMany>` provide the `bidirectional` attribute. Note that the `foreignKey` attribute is always required to identify _which_ association is customized:

```xml
<mappingConfig ...>
    <entityTable table="CHILD">
        <manyToOne bidirectional="false" foreignKey="FK_CHILD_PARENT"/>
    </entityTable>
</mappingConfig>
```

On join tables, the `unidirectional` attribute specifies directionality (`false` in this case means bidirectional):

```xml
<mappingConfig ...>
    <joinTable table='TRADE_RELATIONS' unidirectional='false'/>
</mappingConfig>	
```

### Cascade

The JPA `@ManyToOne`, `@ManyToMany`, `@OneToMany` and `@OneToOne` annotations have a `cascade` attribute that specify which operations to pass down ('cascade') to entities on the other side of the relationship (and possibly down to targets of _their_ relationships).

The cascade setting is not part of the database model, so by default, gentity cannot read it from there. However you can set the `CascadeType` to use by customizing the relationship tables:

* In an `<entityTable/>`, in the `<manyToOne/>` and `<oneToOne/>` customize the respective associations (see section above). These elements have two attributes that control cascading:
  * The `cascade` attribute sets cascading operations performed on the _owning side_ of the relation (the entity represented by the surrounding `<entityTable/>`.
  * The `cascadeInverse` attribute controls cascading operations performed on the _inverse side_ of the relation (the entity we're pointing to).
* In a `<joinTable/>`, the `<ownerRelation/>` and `<inverseRelation/>` child elements have a `cascade` attribute. Depending on which relation element that attribute is set, the _owning_ or the _inverse_ side of the relation is controlled.

The values set on the `cascade` and `cascadeInverse` attributes correspond to the variants of the `javax.persistence.CascadeType` enum:
* `ALL`
* `PERSIST`
* `MERGE`
* `REMOVE`
* `REFRESH`
* `DETACH`

Just like the JPA annotation attributes, attributes allow in the customization file allow for lists of multiple cascade control values. These elements in these lists are separated by whitespace.

For example, to cascade persist operations on the owner-side entities of a many-to-many relation, it would be customized like this:
```
	<joinTable table="BOOK_AUTHOR">
		<ownerRelation foreignKey="FK_BOOKS_AUTHORS_AUTHOR" cascade="PERSIST"/>
		<inverseRelation foreignKey="FK_BOOKS_AUTHORS_BOOK"/>
	</joinTable>
```

To cascade persist and delete operations on the inverse side of a many-to-one relation (typically used for trees that want to persist top-down from parent to child data structures) the customization would look like this:
```
	<entityTable table="CHILD">
		<manyToOne bidirectional="false" foreignKey="FK_CHILD_PARENT" cascadeInverse="PERSIST REMOVE"/>
	</entityTable>
```


# Advanced customization topics

## excluding whole tables or selected columns

For some tables, it may be not desirable to generate entities from them. In other cases, we may want gentity to ignore certain columns.

To achieve this, the gentity file allows those tables and columns to be declared in an `<exclude>` element:

```xml
<mappingConfig ...>
    <!-- exclude the whole `SCHEMA_VERSION` table -->
    <exclude table='SCHEMA_VERSION'/>

    <!-- exclude only the column `METATDATA_LINK` in the `COMPANY` table -->
    <exclude table='COMPANY' column='METADATA_LINK'/>
</mappingConfig>	
```


## Entity class hierarchies

Because JPA supports entity class hierarchies, so does gentity. However, because entity class hierarchies cannot be easily derived from the database model, they need to be specfied explicitely instead. Gentity supports two of the three JPA inheritance strategies: `SINGLE` and `JOINED` (both of which must be supported by JPA implementations; while `TABLE_PER_CLASS` is only optional).

Entity class hierarchies are specified inside an `<entityTable>` element. Because the `<entityTable>` element already indicates the root class, the hierarchy sub-elements specify just the subclasses of the root.
* `SINGLE` strategy: Use the `<singleTableHierarchy>` sub-element
* `JOINED` strategy: Use the `<joinedHierarchy>` sub-element


### SINGLE inheritance strategy

Like its name indicates, the `SINGLE` inheritance strategy stores all data in one table. So to derive an entity class hierarchy from a single table, we need to specify that class hierarchy. To know the exact entity type stored in a table row, a special column holds a type tag called a _discriminator_. Besides the discrimator values for the root and each of the subclasses, we also need to specify the name of the _discriminator column_.

```xml
<mappingConfig ...>

    <entityTable table='LIFEFORM'>
        <singleTableHierarchy>
            <rootEntity discriminatorColumn='KIND' discriminator='LF'/>
            <entity name='Lifeform' discriminator='LF'>
                <entity name='Insect' discriminator='IN'/>
                <entity name='Mammal' discriminator='MA'/>
            </entity>
        </singleTableHierarchy>
    </entityTable>

<mappingConfig ...>
```

The `<rootEntity>` element specifies the discriminator column for the table and the discriminator value for the root entity (in our case `Lifeform`). The `<entity>` elements describe the actual entity hierarchy, each with a discrimiator value and a name for the entity class.

So far, we've only defined the hierarchy. However, because all the data is stored in one table, it is not clear yet which field belongs to which class in the hierarchy. By default, gentity places all fields into the hierarchy root that are not specified explicitely. So in the example above, `Insect` and `Mammal` have no fields at all!

To assign fields to subclasses, we need to reference them from there using the `<field>` element:

```xml
    <entityTable table='LIFEFORM'>
        <singleTableHierarchy>
            <rootEntity discriminatorColumn='KIND' discriminator='LF'/>
            <entity name='Insect' discriminator='IN'>
                <field column='STINGY'/>
            </entity>
            <entity name='Mammal' discriminator='MA'>
                <field column='FURRY'/>
            </entity>
            <entity name='Plant' discriminator='PL'/>
        </singleTableHierarchy>
    </entityTable>
```

Also note that fields can be customized like in an ordinary `<entityTable>` declaration, which of course also includes the root entity of the hierarchy. `<entity>` elements can be nested to create deep class hierarchies.

Foreign keys that target entity tables with a `<singleTableHierarchy>` will by default have the root type as the target type. In our example, the target entity type of such an association (`@ManyToOne` or `@OneToOne`) will be the `Lifeform` entity. However, an entity generated from the `VEGAN` table will only ever want to be associated with a `Plant` entity. To achieve this, we need to narrow down the target type of the association to `Plant` with a customization that looks like this:

```xml
    <entityTable table='VEGAN'>
        <manyToOne foreign_key='fk_vegan_lifeform' inverseEntity='Plant'/>
    </entityTable>
```

The `inverseEntity` attribute is available in `<manyToOne>` and `<manyToMany>`


### JOINED inheritance strategy

The `JOINED` strategy stores all common fields in a root table, and additional, subclass-specific fields in subtables that it joins together when loading an entity. The corresponding table structure uses foreign keys in subclass tables that refer to the superclass' table. However, by default, gentity derives collection tables from a structure like this, so we need to specify it explicitely.

Like `SINGLE`, the `JOINED` strategy also requires discriminator definitions on the `<rootEntity>` and subentity definitions. 

Subclasses are modelled using the `<entityTable>` elements, which behave like their top-level counterparts with regards to their specific customization options, except that they also require the `discrimiator` attribute. The `foreignKey` attribute is required to refer to the foreign key used to join the table to its parent entity table:

```xml
<mappingConfig ...>

    <entityTable table="LIFEFORM">
        <joinedHierarchy>
            <rootEntity discriminatorColumn='KIND' discriminator='LF'/>
            <entityTable table="MAMMAL" discriminator="MA" foreignKey="FK_MAMMAL_LIFEFORM"/>
            <entityTable table="INSECT" discriminator="IN" foreignKey="FK_INSECT_LIFEFORM"/>
        </joinedHierarchy>
    </entityTable>

</mappingConfig>
```

In contrast to the `SINGLE` strategy, in `JOINED` we don't need to assign fields to subclass entities, simply because they are already derived from the entity table. But like in `SINGLE`, `<entityTable>` elements can be nested to create deep entity hierarchies.

## using @IdClass in generated entities

JPA allows to use special types for primary keys, most useful when covering composite primary keys. To specify such a class, use the `idClass` attribute of `<entityTable>`:

```xml
<mappingConfig ...>

    <entityTable table='PERSON' idClass='com.acme.PersonId'>

</mappingConfig>	
```

