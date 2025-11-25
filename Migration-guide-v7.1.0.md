# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM
### IIDM 1.15
#### Adaptations for IIDM 1.15
Downstream projects should:

- Check in their versionable extensions' serializers/deserializers (classes extending AbstractVersionableNetworkExtensionSerDe) that a `SerDeVersion` value supports the new version (1.15) (usually, at least a `SerDeVersion` has its `maxIidmVersionExcluded` attribute set to `null`. In this case, there is nothing to do the the SerDe.);

- Upgrade the version in their XIIDM / JIIDM unit test files corresponding to the current version:

  - For ".xiidm" or ".xml" files: replace `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_14"` with `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_15"`;

  - For ".json" or ".jiidm" files: replace `"version" : "1.14"` with `"version" : "1.15"`.




## CGMES
### Detailed DC model CGMES import/export
The `CgmesModel` interface has been modified, a new method must now be implemented:
```java
PropertyBags dcNodes();
```

### SV data at CGMES update
- `DCLinkUpdate.DefaultData` record has 2 new attributes `double poleLosses1` and `double poleLosses2`.
- CGMES conversion's `com.powsybl.cgmes.conversion.elements.transformers.TapChanger` class has no more `setSolvedTapPosition(Integer)` and `Integer getSolvedTapPosition()` methods.

### Renaming CGMES shortcircuit package
Package `com.powsybl.cgmes.shorcircuit` was renamed into `com.powsybl.cgmes.shortcircuit`. (Fixes "shor**t**" )


### CGMES metadata models cleanup

The CGMES profile IDs are no more stored as properties of the network at the import.
They were previously stored twice: as properties and in the CgmesMetadataModels extension.

If you relied on these properties, you can replace your usages:

```java
String id = network.getProperty(Conversion.CGMES_PREFIX_ALIAS_PROPERTIES + profile + "_ID");
```

by

```java
CgmesMetadataModels models = network.getExtension(CgmesMetadataModels.class);
CgmesMetadataModel profileModel = models.getModelForSubset(CgmesSubset.valueOf(profile)).orElseThrow();
String id = profileModel.getId();
```

### CIM characteristics cleanup

The topology kind of the imported CGMES dataset is no more stored as properties of the network at the import.
It was previously stored twice: as a property and in the CimCharacteristics extension.

If you relied on this property, you can replace your usages:

```java
String topologyKind = network.getProperty(Conversion.NETWORK_PS_CGMES_MODEL_DETAIL);

// Possible values:
// - Conversion.NETWORK_PS_CGMES_MODEL_DETAIL_BUS_BRANCH (="bus-branch")
// - Conversion.NETWORK_PS_CGMES_MODEL_DETAIL_NODE_BREAKER (="node-breaker")
```

by

```java
CimCharacteristics cimCharacteristics = network.getExtension(CimCharacteristics.class);
CgmesTopologyKind topologyKind = cimCharacteristics.getTopologyKind();

// Possible values:
// - CgmesTopologyKind.NODE_BREAKER
// - CgmesTopologyKind.BUS_BRANCH
```

As a consequence, the following constants (which are now useless) have been removed:
- `Conversion.NETWORK_PS_CGMES_MODEL_DETAIL`;
- `Conversion.NETWORK_PS_CGMES_MODEL_DETAIL_BUS_BRANCH`;
- `Conversion.NETWORK_PS_CGMES_MODEL_DETAIL_NODE_BREAKER`.


## Commons
### Removal of ReportNode withMessageTemplate(String, String)
The deprecated `ReportNodeAdderOrBuilder.withMessageTemplate(String key, String messageTemplate)` method was removed.  
If you still use it, you have two options:

#### Option 1: internationalize your application/library
You can internationalize your application/library.  On this subject, see:
  - the powsybl-core 6.7.0 migration guide, section "[Report node V3 for i18n](https://github.com/powsybl/powsybl-core/wiki/Migration-guide-v6.7.0)";
  - the "[Internationalization](https://powsybl.readthedocs.io/projects/powsybl-core/en/v6.8.1/user/functional_logs/i18n.html)" page in ReadTheDocs.

When creating a new root report node, you should now use `withMessageTemplate(templateKey)` to use a template defined in your i18n bundle.

#### Option 2: use the loose mode
If you don't want to internationalize your application/library, you can use the ReportNode loose mode. To do this:
- at the root `ReportNode` creation, call `.withStrictMode(false)` on the builder.
- every time `ReportNodeAdderOrBuilder.withMessageTemplate(String key, String messageTemplate)` is used, remove the first parameter (`String key`).

When the loose mode is set on a ReportNode, the missing keys will be directly displayed (with the values replacement support) instead of being replaced by a "Missing key" message.




## Contingency
### List package renaming
All classes from `com.powsybl.contingency.contingency.list` package have been moved to `com.powsybl.contingency.list`.


## LoadFlow
### Specific LoadFlow parameters

`LoadFlowProvider`s should now implement `getRawSpecificParameters` (new method) instead of `getSpecificParameters`.

`getSpecificParameters` is now meant to override values if a default loadflow parameter loader is available. The default implementation of the `LoadFlowProvider` interface honors the contract and is based on `getRawSpecificParameters`.

`LoadFlowProvider` implementations can just rename their old method `getSpecificParameters` to `getRawSpecificParameters`.





<br/>





# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers
## AC/DC Converters without a PCC Terminal

Custom IIDM implementations should adapt to the updated AC/DC Converters validation rules tested in IIDM TCK:
- `com.powsybl.iidm.network.tck.AbstractAcDcConverterTest#testCreationError`
- `com.powsybl.iidm.network.tck.AbstractAcDcConverterTest#testTwoAcTerminals`

## Droop control mode for AC/DC converters

If you defined your own IIDM implementation, you should:
- Write your own implementations of `DroopCurve` and `DroopCurveAdder`
- Implement the following methods in your `AcDcConverter` implementations:
  - `DroopCurveAdder newDroopCurve()`
  - `DroopCurve getDroopCurve()`

## Store the locale targetV of a generator
IIDM implementations should now implement the following new methods:
- `Generator.getEquivalentLocalTargetV()`
- `Generator.setTargetV(double targetV, double equivalentLocalTargetV)`
- `GeneratorAdder.setTargetV(double targetV, double equivalentLocalTargetV)`

<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

