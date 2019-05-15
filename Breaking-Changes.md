# powsybl-core 2.5.0

### Remove deprecated cim1 modules

The modules `cim1-converter` and `cim1-model` were [[deleted|https://github.com/powsybl/powsybl-core/pull/723]] in this version. In order to import CIM14 files, now use the CGMES converter with the modules `cgmes-conversion` and `cgmes-model`. They handle the modeling and conversion of CIM14 and CIM16 files.

### Remove generics from the `ContingenciesProviderFactory` interface

The `create` methods in `ContingenciesProviderFactory` interface [[do not return generic types anymore|https://github.com/powsybl/powsybl-core/pull/782]]. It can be an issue if the generic type is explicit in the method call:
```java
class MyContingenciesProviderImpl implements ContingenciesProvider {
  ... // code
}

public void myMethod() {
  ContingenciesProviderFactory factory = ... // creation of an instance of ContingenciesProviderFactory

  // error in this version
  MyContingenciesProviderImpl myContingenciesProviderImpl = factory.<MyContingenciesProviderImpl>create(); 
}
```

As a workaround, you can either try to cast as your wanted type if possible:
```java
class MyContingenciesProviderImpl implements ContingenciesProvider {
  ... // code
}

public void myMethod() {
  ContingenciesProviderFactory factory = ... // creation of an instance of ContingenciesProviderFactory

  // no error if this is indeed a MyContingenciesProviderImpl instance
  MyContingenciesProviderImpl myContingenciesProviderImpl = (MyContingenciesProviderImpl) factory.create(); 
}
```
or explicitly create an implementation of `ContingenciesProviderFactory` whose `create` method returns `MyContingenciesProviderImpl`:
```java
class MyContingenciesProviderImpl implements ContingenciesProvider {
  ... // code
}

class MyContingenciesProviderFactoryImpl implements ContingenciesProviderFactory {
  @Override
  public MyContingenciesProviderImpl create() {
      ... // code creating and returning an instance of MyContingenciesProviderImpl
  }
  ... // code
}

public void myMethod() {
  MyContingenciesProviderFactoryImpl factory = ... // creation of an instance of MyContingenciesProviderFactoryImpl

  // no error
  MyContingenciesProviderImpl myContingenciesProviderImpl = factory.create(); 
}
```

### Remove deprecated `newShunt`, `getShunts` and `getShuntStream` methods

The methods `getShunts` and `getShuntStream` of the `Bus` interface and the methods `newShunt`, `getShunts` and `getShuntStream` of the `VoltageLevel` interface are now [[deleted|https://github.com/powsybl/powsybl-core/pull/780]].
Respectively use:
- `bus.getShuntCompensators()` instead of `bus.getShunts()`
- `bus.getShuntCompensatorStream()` instead of `bus.getShuntStream()`
- `voltageLevel.newShuntCompensator()` instead of `voltageLevel.newShunt()`
- `voltageLevel.getShuntCompensators()` instead of `voltageLevel.getShunts()`
- `voltageLevel.getShuntCompensatorStream()` instead of `voltageLevel.getShuntStream()`
