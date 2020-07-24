# The Gentity File

While default rules for generating JPA entities cover many cases, more often than not users want to customize what is generated. As an overview, here are a couple of things that can be customized:
* fields:
  * name, prefixes, suffixes
* entities:
  * associations (bidirectional, unidirectional, foreign key)
  * inheritance hierarchies

Some features like enum fields or inheritance can only be enabled with a gentity file, because there is no unabiguous way to derive that from a database model.

## Getting started

A gentity file is an XML description on how the generated entities should _differ_ from the default generation rules (see [Generator Principles](Generator-Prinziples)). To use it you'll have to create an 'empty' gentity file first:
```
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

The declarations in the file above ensure that the file is recoginized by gentity and that your IDE can pick up it's syntax, so you'll have code completion when you edit it (e.g. [NetBeans](https://www.netbeans.org) supports this quite well). Make sure that the version number in the `schemaLocation` attribute's path is always up to date with your the gentity release you are using, so that you can use all of its features.

You'll also have to configure the gentity file in the Maven plugin's `<configuration>` section, as `<mappingConfigFile>`.

After you configured the gentity file, build your project to see if it is using it. The Maven output of the gentity plugin should contain line saying something like `Gentity file: <your-gentity-file>`.

You now have a gentity file that you can use to customize your generated entities. The following sections will show you the details on what can be customized.


## Customization basics

The gentity file starts with a `<mappingConfig>` root tag, under which all customizations are placed. On that root level, tables are specified for which the default generator rules are overridden. For instance, to make the entity class derived from a table `employee` implement the Java interface `com.acme.Person`, the corresponding gentity file looks like this (we omit the root attributes for readability):

```xml
<mappingConfig ...>
	<entityTable table='EMPLOYEE' implements="com.acme.Person"/>
</mappingConfig>
```

Note that multiple tables can be specified here, each customizing the entity that is generated from it.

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
		<field column='STATE' name='firstName' enumType='com.acme.JobState'/>
	</entityTable>
</mappingConfig>	
```


## using `@IdClass` in generated entities

JPA allows to use special types for primary keys, most useful when covering composite primary keys. The class to use is specfied in the `idClass` attribute of `<entityTable>`:

```xml
<mappingConfig ...>
	<entityTable table='PERSON' idClass='com.acme.PersonId'>
</mappingConfig>	
```

