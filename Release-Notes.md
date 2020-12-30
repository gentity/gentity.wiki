# 0.25

* [#28](https://github.com/gentity/gentity/issues/28) Support for `cascade` and `cascadeInverse` attributes
* [#20](https://github.com/gentity/gentity/issues/20) Required `@Id` fields now must be initialized via arguments passed to the entity constructor or the new `buildWithId()` builder method


# 0.24

* [#27](https://github.com/gentity/gentity/issues/27) Support for derived identities, also fixes formerly broken code generation for this case.


# 0.23

* Add Hibernate to test suite so we now test with both EclipseLink and Hibernate
* Fix various issues occurring with Hibernate


# 0.22
* [#24](https://github.com/gentity/gentity/issues/24) Generate `@IdClass` automatically
* [#23](https://github.com/gentity/gentity/issues/23) Improve SQL server support
* [#26](https://github.com/gentity/gentity/issues/26) and [#6](https://github.com/gentity/gentity/issues/6) Improve builders for bidirectional update case
* Improve DBS file format compatibility