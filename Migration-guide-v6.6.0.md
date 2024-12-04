# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM

### Network events
In this release, `NetworkListener` has been modified with breaking changes:
 - `onUpdate` and `onExtensionUpdate` overload without variant ID have been removed, we expect now to have one with variant ID to use everywhere and with a null `variantId` in case of an attribute that does not depend on variant.
 - `onElementAdded` has been renamed `onPropertyAdded` and default empty implementation has been removed
 - `onElementReplaced` has been renamed `onPropertyReplaced` and default empty implementation has been removed 
 - `onElementRemoved` has been renamed `onPropertyRemoved` and default empty implementation has been removed 
 - default empty implementation of `onVariantCreated`, `onVariantOverwritten`, `onVariantRemoved` have been removed

Substation `geographicalTags` attribute is no more an (old) element type notification but a standard attribute notification
 


## CGMES
### Line and substation containers

- `Conversion.getFictitiousVoltageLevelForNodeInContainer(String containerId, String nodeId)`
was removed.  
Instead, use `SubstationIdMapping.getFictitiousVoltageLevelForContainer(String containerId, String nodeId)`.

- `CgmesModel` has two new methods that should be implemented if you have classes implementing this interface:
  - `Optional<String> node(CgmesTerminal t, boolean nodeBreaker);`
  - `Optional<CgmesContainer> nodeContainer(String nodeId);`

- `SubstationIdMapping` was renamed to `NodeContainerMapping`.  
As a consequence, method `substationIdMapping()` of `com.powsybl.cgmes.conversion.Context` was renamed to `nodeContainerMapping()`.


### Non-linear shunt conversion performances

Interface `CgmesModel` has a new method that should be implemented if you have classes implementing this interface:
  - `PropertyBags nonlinearShuntCompensatorPoints()`


## Math

### UndirectedGraph notification deactivation
Starting from this release, default implementations for `addVertexIfNotPresent` and `vertexExists` methods have been removed from `UndirectedGraph` interface.

## AMPL
### AMPL export v1.2
Users of AMPL export will need to adapt the AMPL import they are using to take account of:
- the new columns in version 1.2:
  - generator table: `"condenser"`;
  - LCC converter stations table: `"q0 (MVar)"`;
  - HVDC line table: `"ac emul."`, `"P offset (MW)"` and `"k (MW/rad)"`
- the name change in the battery table:
  - `"q0 (MW)"` => `"q0 (MVar)"`

They can also export their AMPL files in the previous version (v1.1) by using the `iidm.export.ampl.export-version` export property:
```java
AmplExporter exporter;
// ...
Properties properties = new Properties();
properties.put("iidm.export.ampl.export-version", "1.1");
exporter.export(network, properties, dataSource);
```

<br/>

# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers

## New method in Boundary interface
Custom IIDM implementations that are implementing the `Boundary` interface (which is not necessarily the case) should add the following method to their implementation:
- `getI()`

## New method in RemoteReactivePowerControl extension

Custom IIDM implementation maintainers should implement the following method in their `RemoteReactivePowerControl` implementations:
- `RemoteReactivePowerControl setRegulatingTerminal(Terminal regulatingTerminals);`

## New method in VoltageLevel

Custom IIDM implementation maintainers should implement the following method in their `VoltageLevel` implementations:
- `void convertToTopology(TopologyKind newTopologyKind);`

<br/>


# ![Test Data Change](https://img.shields.io/badge/-Test%20Data%20Change-c98e00.svg) Changes in the test data 

## CGMES

### Simplifying unit tests

The following methods of `CgmesConformity1ModifiedCatalog`, were removed:
- `miniGridNodeBreakerMissingVoltageLevel()`
- `miniNodeBreakerCimLine()`
- `miniNodeBreakerSwitchBetweenVoltageLevelsOpen()`
- `miniNodeBreakerJoinVoltageLevelSwitch()`
- `miniNodeBreakerJoinVoltageLevelTx()`
- `miniNodeBreakerSubstationNode()`

They were used for unit testing, but they relied on big CGMES files ; this slowed the tests execution. If you still need to use them, you can retrieve the methods at [this URL](https://github.com/powsybl/powsybl-core/blob/5e36b26d8736f03a4a6edd6f42a5e6f4c52d7972/cgmes/cgmes-conformity/src/main/java/com/powsybl/cgmes/conformity/CgmesConformity1ModifiedCatalog.java) and the corresponding CGMES files in [this directory](https://github.com/powsybl/powsybl-core/tree/5e36b26d8736f03a4a6edd6f42a5e6f4c52d7972/cgmes/cgmes-conformity/src/main/resources/conformity-modified/cas-1.1.3-data-4.0.3/MiniGrid/NodeBreaker). 


### Generator targetV in Eurostag tutorial tests

There was an inconsistency in the following methods of `EurostagTutorialExample1Factory`:
- `createWithRemoteVoltageGenerator()`
- `createWithRemoteReactiveAndVoltageGenerators()`

To solve it, the `targetV` on generator of ID `"GEN"` is now set to `399 kV` instead of `24.5 kV` for these methods.  
This may have an impact on your projects' unit tests if you use them.