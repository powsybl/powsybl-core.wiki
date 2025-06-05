# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## Commons

## IIDM
### New parameter for ValidationUtil.validate

The `boolean throwException` parameter of `ValidationUtil.validate(...)` was replaced by an enum value.
If you used this method, you can use one of the following values:
- `ValidationUtil.ActionOnError.THROW_EXCEPTION`: throw an exception if an error is detected - corresponds to older `throwException` = `true`);
- `ValidationUtil.ActionOnError.LOG_ERROR`: report all the errors in the given reportNode and on the console - corresponds to older `throwException` = `false`);
- `ValidationUtil.ActionOnError.IGNORE`: ignore all the errors (no exception, no logs and no reports)

## Identifiers
### UTF-16 support in IdWithWildcardsNetworkElementIdentifier

- The JSON serialization of `IdWithWildcardsNetworkElementIdentifier` now contains a `wildcard` attribute. When reading a JSON without this attribute, the default wildcard (`?`) is used.
- As a consequence, the serializations of the following elements (which can contain a `IdWithWildcardsNetworkElementIdentifier`) are potentially impacted. Their serialization version numbers were increased:

| Category | Element | Previous version | New version |
| --- | --- | --- | --- |
| Action list | `ActionList` | `1.1` | `1.2` |
| Contingency list | `IdentifierContingencyList` | `1.2` | `1.3` |
| Contingency list | `ListOfContingencyLists` | `1.0` | `1.1` |

:warning: *The JSON serialized version of these elements (action or contingency list) may be not readable with older versions of PowSyBl.*

Also, this change of serialization versions can have an impact on your unit tests (if you use a JSON serialized object as a reference).

## CGMES
### Unit tests refactoring

The following methods of `CgmesConformity1ModifiedCatalog`, were removed:
- `smallNodeBreakerHvdcDcLine2Inverter1Rectifier2()`
- `smallNodeBreakerHvdcDcLine2BothConvertersTargetPpcc1inverter2rectifier()`
- `smallNodeBreakerHvdcDcLine2BothConvertersTargetPpcc1rectifier2inverter()`
- `smallNodeBreakerHvdcVscReactiveQPcc()`
- `smallNodeBreakerHvdcNanTargetPpcc()`
- `smallNodeBreakerHvdcMissingDCLineSegment()`
- `smallNodeBreakerHvdcMissingAcDcConverters()`
- `smallNodeBreakerHvdcTwoDcLineSegments()`
- `smallNodeBreakerHvdcTwoDcLineSegmentsOneTransformer()`
- `smallNodeBreakerHvdcTwoAcDcConvertersOneDcLineSegments()`
- `smallNodeBreakerHvdcWithTransformers()`
- `smallNodeBreakerHvdcWithTwoTransformers()`
- `smallNodeBreakerHvdcWithDifferentConverterTypes()`
- `smallNodeBreakerHvdcWithVsCapabilityCurve()`
- `smallNodeBreakerVscConverterRemotePccTerminal()`
- `smallNodeBreakerHvdcTwoAcDcConvertersTwoDcLineSegments()`
- `smallNodeBreakerHvdcTwoAcDcConvertersTwoDcLineSegmentsNoAcConnectionAtOneEnd()`

They were used for unit testing, but they relied on big CGMES files ; this slowed the tests execution. If you still need to use them, you can retrieve the methods at [this URL](https://github.com/powsybl/powsybl-core/blob/v6.7.0/cgmes/cgmes-conformity/src/main/java/com/powsybl/cgmes/conformity/CgmesConformity1ModifiedCatalog.java) and the corresponding CGMES files in [this directory](https://github.com/powsybl/powsybl-core/tree/v6.7.0/cgmes/cgmes-conformity/src/main/resources/conformity-modified/cas-1.1.3-data-4.0.3). 



## Quality
### Equipments class' removal
Starting from this release, the previously deprecated `Equipments` class has been removed from iidm API. If you were using `getConnectionInfoInBusBreakerView(Terminal t)`, use the following code instead:
```java
connected = t.getBusBreakerView().getBus();
bus = Optional.ofNullable(t.getBusBreakerView().getBus()).orElse(t.getBusBreakerView().getConnectableBus());
```



<br/>




# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers

## New method in `ThreeWindingsTransformer`
Custom IIDM implementation maintainers should implement the following method in their `ThreeWindingsTransformer`'s implementations:
```java
Terminal getTerminal(String voltageLevelId);
```

<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

## CGMES post processors' methods deprecation

If you called one of these methods, you should use their new signatures instead (old signatures are now deprecated):
- `CgmesAnalogPostProcessor.process(...)`
- `CgmesDiscretePostProcessor.process(...)`

They both now take a `Map<String, PropertyBag> idToBayBag` instead of a `PropertyBags bays`.

