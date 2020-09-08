# New features

## Add a type to aliases

Since release 3.7.0, aliases now can have a `type` `String` attribute. In order to add an alias with a type, do:
```java
identifiable.addAlias("alias", "aliasType");
```
If the type is not specified, the alias is considered without type.