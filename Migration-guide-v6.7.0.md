# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## UCTE
### New UCTE naming strategy

If you have a custom UCTE naming strategy (i.e. a class implementing `com.powsybl.ucte.converter.NamingStrategy`), you should implement the following method:
- `void initializeNetwork(Network network);`

<br/>
By default, the "Default" naming strategy is used when exporting a network in UCTE.
If you want to use the new naming strategy, you should define the following property in your configuration:
- `ucte.export.naming-strategy`: `Counter`


<br/>

## CGMES
### Replacing `CGMES.switchType` property
Any access to the `CGMES.switchType` property should be replaced with `CGMES.originalClass` property. For instance:
```java
String cgmesSwitchType = network.getSwitch("someSwitchUUID").getProperty("CGMES.switchType");
```
should be replaced by:
```java
String cgmesSwitchType = network.getSwitch("someSwitchUUID").getProperty(Conversion.PROPERTY_CGMES_ORIGINAL_CLASS);
```

Similarly, any network saved to a serialized IIDM file should be updated by replacing all occurences of `CGMES.switchType` with `CGMES.originalClass` property, in case the network needs to be exported to CGMES and the original CGMES switch types are needed.
You could do this with following code:
```java
for (Switch s : network.getSwitches()) {
    String cgmesSwitchType = s.getProperty("CGMES.switchType");
    if (cgmesSwitchType != null) {
        s.setProperty("CGMES.originalClass", cgmesSwitchType);
    }
}
```

### Refactor grouped queries

Methods removed from `CgmesModel`:
- `Map<String, PropertyBags> groupedTransformerEnds()`
- `List<String> ratioTapChangerListForPowerTransformer(String powerTransformerId)`
- `PropertyBags ratioTapChangerTable(String tableId)`
- `List<String> phaseTapChangerListForPowerTransformer(String powerTransformerId)`
- `PropertyBags phaseTapChangerTable(String tableId)`
- `PropertyBags nonlinearShuntCompensatorPoints(String shuntId)`

Have been replaced by these methodes in `Context`:
- `public PropertyBags transformerEnds(String transformerId)`
- `public PropertyBags ratioTapChangers(String transformerId)`
- `public PropertyBags ratioTapChangerTablePoints(String tableId)`
- `public PropertyBags phaseTapChangers(String transformerId)`
- `public PropertyBags phaseTapChangerTablePoints(String tableId)`
- `public PropertyBags nonlinearShuntCompensatorPoints(String shuntId)`

Also, in `CgmesModel`, the following methods have been renamed for more consistency:
- `ratioTapChangerTablesPoints()` into `ratioTapChangerTablePoints()`
- `phaseTapChangerTablesPoints()` into `phaseTapChangerTablePoints()`


### Unit tests refactoring

The following methods of `CgmesConformity1ModifiedCatalog`, were removed:
- `miniNodeBreakerLoadBreakSwitch()`
- `miniNodeBreakerProtectedSwitch()`
- `miniNodeBreakerInternalLineZ0()`
- `miniNodeBreakerTerminalDisconnected()`
- `microGridBaseCaseNLSwitchWithoutName()`
- `microGridBaseCaseNLSwitchTypePreserved()`
- `miniGridNodeBreakerSwitchTypePreserved()`

They were used for unit testing, but they relied on big CGMES files ; this slowed the tests execution. If you still need to use them, you can retrieve the methods at [this URL](https://github.com/powsybl/powsybl-core/blob/5e36b26d8736f03a4a6edd6f42a5e6f4c52d7972/cgmes/cgmes-conformity/src/main/java/com/powsybl/cgmes/conformity/CgmesConformity1ModifiedCatalog.java) and the corresponding CGMES files in [this directory](https://github.com/powsybl/powsybl-core/tree/5e36b26d8736f03a4a6edd6f42a5e6f4c52d7972/cgmes/cgmes-conformity/src/main/resources/conformity-modified/cas-1.1.3-data-4.0.3). 




<br/>




# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers

## Initialize an adder with an existing object
Custom IIDM implementation maintainers should add the following methods:
- in their `Network` implementations:
  - `LineAdder newLine(Line line)`.
- in their `Substation` implementations:
  - `TwoWindingsTransformerAdder newTwoWindingsTransformer(TwoWindingsTransformer twoWindingsTransformer)`.



<br/>


# ![Test Data Change](https://img.shields.io/badge/-Test%20Data%20Change-c98e00.svg) Changes in the test data 

