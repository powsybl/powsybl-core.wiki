## Configuration Changes
The PlatformConfig.defaultConfig() method now requires the user to choose an implementation of the new PlatformConfigProvider interface. To fix the exception, you must add one of the following dependency to your `pom.xml`:

For all usages but tests:
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-config-classic</artifactId>
  <version>3.0.0</version>
</dependency>
```

For tests:
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-config-test</artifactId>
  <version>3.0.0</version>
  <scope>test</scope>
</dependency>
```
## Loadflow API change
 - `LoadFlowFactory` has been removed.
 - Loadflow implementations must inherit from `LoadFlowProvider` and not `LoadFlow` anymore and configured to be accessible though `java.util.ServiceLoader`.
 - `LoadFlow` is now a utility class which the the unique entry point for running a loaflow.

To run a loadflow using default implementation:
```java
LoadFlowResult result = LoadFlow.run(network);
```

To run a loaflow using a specific implementation:
```java
LoadFlowResult result = LoadFlow.find("MyLf").run(network);
```

Default implementation is chosen using the following rules:
  - if no implementation is found an exception is raised.
  - if only one implementation of `LoadFlowProvider` is found in the classpath, it is the default implementation
  - if more than one implementation is found in the classpath, additional configuration is needed in the platform config to select to default implementation by its name:
```yml
load-flow:
    default: MyLf
```

## Deprecated getMaximumB() in ShuntCompensator

The method `getMaximumB()` in `ShuntCompensator` interface has been deprecated. From now, replace your code as below:
```java
double maxB = shuntCompensator.getMaximumB();
```
should become:
```java
double maxB = shuntCompensator.getbPerSection() * shuntCompensator.getMaximumSectionCount();
```

## ValidationWriterFactory::create with a TableFormatterConfig argument
The recently added (in powsybl 2.5.0) ValidationWriterFactory::create method which takes a TableFormatterConfig argument has been removed. The deprecated overload of ValidationWriterFactory::create which does *not* take a TableFormatterConfig argument has been undeprecated and should be reused instead.

## Replace getProperties() in Identifiable by setProperty() and getProperty()

The method `getProperties()` in `Identifiable`, used to get and update properties of an `Identifiable` object, has been deprecated. From now, replace your code as below:
```java
generator.getProperties().put("name", "value");
```
should become:
```java
generator.setProperty("name", "value");
```
and
```java
String value = generator.getProperties().getProperty("name");
```
should become:
```java
String value = generator.getProperty("name");
```
## Make CGMES catalogs final

`CgmesConformity1Catalog`, `CgmesConformity1ModifiedCatalog`, `CgmesConformity1NetworkCatalog`, `Cim14SmallCasesNetworkCatalog` and `Cim14SmallCasesCatalog` have been made `final`. From now, creating a new instance of the class is not needed to use one of their network creation method. For example, you have to replace:
```java
Network network = new Cim14SmallCasesCatalog().ieee14();
```
by:
```java
Network network = Cim14SmallCasesCatalog.ieee14();
```