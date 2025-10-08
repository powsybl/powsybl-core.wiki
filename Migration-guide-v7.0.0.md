# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## Compatibility
### Java version support
PowSyBl-Core now only supports Java 21 and higher. Please check that your installed SDK is still compatible. If you are using Ubuntu 20.04 LTS and the preinstalled Maven version, you will need to upgrade your Maven version too at least up to a version 3.9.x.

## IIDM

### AC/DC converters
If you listened to the AC/DC converters' notifications, you should be aware that the notification attributes for DC Terminal was changed as follows:
- `pX` -> `p_dcX`
- `iX` -> `i_dcX`
- `connectedX` ->`connected_dcX`
where X is the DC terminal side or number (1 or 2).

### Extensions
#### Refacto
Starting from this release, `AbstractVersionableNetworkExtensionSerDe` constructor now takes only 3 arguments:
- An extensionName, like before
- An extensionClass, like before
- An array of versions

The versions are objects extending `SerDeVersion` and defined in each extension. Each version is storing the following attributes:
- the resource path to the xsd
- the namespace URI
- the namespace default prefix,
- the version numbers
- the minimal (included) and maximal (excluded) IIDM versions compatible with the present extension version
- the serialization name

A few methods can be removed from the extensions as they are now defined in `AbstractVersionableNetworkExtensionSerDe`: `getXsdAsStream()`, `getXsdAsStreamList()`.
Depending on the expected behavior, you might have to override some methods from `AbstractVersionableNetworkExtensionSerDe`, like `getVersion`, `getDefaultVersion()`, etc.

#### LegFortescue
Custom IIDM implementations' maintainers should define their own implementation of `LegFortescue`.


#### Geo-data format change

Users previously importing data with ODRE format have to swap to importing data with GeoJSON format by changing the classes used in their code, as well as the imported files:

| ODRE classes (now removed) | GeoJSON classes |
|---------------------|--------------------------|
| OdreGeoDataAdder | GeoJsonDataAdder |
| OdreGeoDataCsvLoader | GeoJsonDataLoader |
| OdreGeoDataAdderPostProcessor | GeoJsonAdderPostProcessor |
| GeographicDataParser | GeoJsonDataParser |

Geographical data for lines was previously divided between aerial lines and underground lines. It is now expected to be all in a single file for all lines.

#### Filtering import and export extensions
- Method `AbstractOptions.setExtensions(Set<String>)` was renamed `setIncludedExtensions(Set<String>)`
- Method `AbstractOptions.addExtension(String)` was renamed `addIncludedExtension(String)`
- Property **`"iidm.import.xml.extensions"`** was replaced by **`"iidm.import.xml.included.extensions"`**
  - As a consequence `AbstractTreeDataImporter.EXTENSIONS_LIST` was replaced by `AbstractTreeDataImporter.EXTENSIONS_INCLUDED_LIST`
- Property **`"iidm.export.xml.extensions"`** was replaced by **`"iidm.export.xml.included.extensions"`**
  - As a consequence `AbstractTreeDataExporter.EXTENSIONS_LIST` was replaced by `AbstractTreeDataExporter.EXTENSIONS_INCLUDED_LIST`

### TCK
#### More defined ThreeWindingsTransformerAdder checks
For custom IIDM implementations' users only (powsybl-core IIDM implementation is not concerned):

Previously the TCK didn't define precisely when the checks on the 3WT legs were performed. It could have been during the construction of the 3WT (in the `ThreeWindingsTransformerAdder.add()` method) — as it is done in the powsybl-core IIDM implementation, or directly when the leg was added in the 3WT adder (in the `ThreeWindingsTransformerAdder.LegAdder.add()` method).

Now, the TCK states that these checks are performed at the 3WT's construction.


## CGMES
### OperationalLimitSet name and rdfid storage in IIDM
CGMES OperationalLimitSet name and rdf:id shouldn't be looked for on IIDM Line, TwoWindingsTransformer, ThreeWindingsTransformer's Leg and DanglingLine anymore, in the `"CGMES.OperationalLimitSet_identifiers"` property.
Instead, these values are now stored directly on IIDM OperationalLimitsGroup in new properties named `"CGMES.OperationalLimitSetName"` and `"CGMES.OperationalLimitSetRdfID"`.

Note that the old property is no more used (not generated nor read).

### CGMES import update
These changes concern you only if you override or directly call specific inner methods of the CGMES import:

<details>
<summary>Expand for more details</summary>

#### CGMES import changes

The `CgmesModelFactory.copy(CgmesModel cgmes)` method, which wasn't used, was removed.
If you need it, you can retrieve it [here](https://github.com/powsybl/powsybl-core/blob/fa21e0a4b9f6c75aa2017a18d7b691ac55e3ec56/cgmes/cgmes-model/src/main/java/com/powsybl/cgmes/model/CgmesModelFactory.java#L88). You'll only have to adapt it to use as the additional `queryCatalogName` parameter in the `CgmesModelTripleStore` constructor:
- `QUERY_CATALOG_NAME_INIT`, if you want to load the network from the EQ file;
- `QUERY_CATALOG_NAME_UPDATE`, if you want to update the network with SSH / SV values.

In `CgmesReport`, both `invalidAngleVoltageBusReport(...)` and `invalidAngleVoltageNodeReport(...)` were replaced by `invalidAngleVoltageReport(...)`.

If you implement your own `CgmesModel`, you should define the following methods:
```java
PropertyBags svVoltages();
PropertyBags generatingUnits();
```

In `AbstractConductingEquipmentConversion`:
- The following methods were removed:

```java
public static void connect(Context context, InjectionAdder<?, ?> adder, String busId, boolean connected, int node)

public void connect(BranchAdder<?, ?> adder);

public void connect(BranchAdder<?, ?> adder,
        String iidmVoltageLevelId1, String busId1, boolean t1Connected, int node1,
        String iidmVoltageLevelId2, String busId2, boolean t2Connected, int node2)

public static void connect(Context context, BranchAdder<?, ?> adder,
        String iidmVoltageLevelId1, String busId1, boolean t1Connected, int node1,
        String iidmVoltageLevelId2, String busId2, boolean t2Connected, int node2)

public void connect(BranchAdder<?, ?> adder, boolean t1Connected, boolean t2Connected)
public void connect(BranchAdder<?, ?> adder, boolean t1Connected, boolean t2Connected, boolean branchIsClosed)

PowerFlow powerFlowSV()

int iidmNode(int n, boolean equipmentIsConnected);

public void connect(VoltageLevel.NodeBreakerView.SwitchAdder adder, boolean open);
public void connect(VoltageLevel.BusBreakerView.SwitchAdder adder, boolean open);

boolean terminalConnected();

public void connect(InjectionAdder<?, ?> adder);

public PowerFlow stateVariablesPowerFlow(int n);
PowerFlow powerFlow();
PowerFlow powerFlowSV(int n);

protected void convertedTerminals(Terminal... ts);

protected double p0();
protected double q0();
```

- The following methods take an additional parameter `String originalClass`:
```java
public DanglingLine convertToDanglingLine(String eqInstance, int boundarySide, String originalClass);
public DanglingLine convertToDanglingLine(String eqInstance, int boundarySide, double r, double x, double gch, double bch, String originalClass);
```

- The following method is now `protected`:
```java
protected static void computeFlowsOnModelSide(DanglingLine danglingLine, Context context);
```

- The `connect` method was replaced by:
```java
public void connectWithOnlyEq(InjectionAdder<?, ?> adder, int terminal);
```


`HvdcConverterConversion` constructor has no more `double lossFactor` parameter. It is now used as parameter for the `update(...)` method.

The following methods of `RegulatingControlMapping.RegulatingControl` were removed:
```java
public double getTargetValue()
public double getTargetDeadBand()
```

The following methods of `CgmesBoundary` were removed:

```java
public boolean hasPowerFlow(String node);
public PowerFlow powerFlowAtNode(String node);
public void addPowerFlowAtNode(String node, PowerFlow f);
public void addVoltageAtBoundary(String node, double v, double angle);
public boolean hasVoltage(String node);
public double vAtBoundary(String node);
public double angleAtBoundary(String node);
```

The `PowerFlow fother` parameter of the following method of `EquivalentInjectionConversion` was removed:
```java
public DanglingLine convertOverDanglingLine(DanglingLineAdder adder);
```

The following method of `AbstractBranchConversion` has an additional `String originalClass` parameter:
```java
protected void convertBranch(double r, double x, double gch, double bch, String originalClass);
```

The following methods of `NodeMapping` were removed:
```java
public NodeMapping(Context context);
// replaced by "public NodeMapping()"

public int iidmNodeForTerminal(CgmesTerminal t, boolean isSwitchEnd, VoltageLevel vl);
public int iidmNodeForTerminal(CgmesTerminal t, boolean isSwitchEnd, VoltageLevel vl, boolean equipmentIsConnected);
// Both replaced by "public int iidmNodeForTerminal(CgmesTerminal t, VoltageLevel vl)"
```

The following method of `ACLineSegmentConversion` was moved to `TieLineConversion`:
```java
public static void convertToTieLine(Context context, DanglingLine dl1, DanglingLine dl2);
```

The following methods of `SvInjectionConversion` were removed:

```java
public SvInjectionConversion(PropertyBag p, Context context);
public boolean valid();
public void convert();
```

The following methodof `DCLinkUpdate` takes an additional parameter:
```java
public DCLinkUpdate(HvdcLine hvdcLine, PropertyBag converter1, PropertyBag converter2, DefaultData defaultData);
# Before, it was:
# public DCLinkUpdate(HvdcLine hvdcLine, PropertyBag converter1, PropertyBag converter2);
```


</details>




## PSS/E
### Improve substations with areas support

The `ContainersMapping#create(...)` method has an additional parameter: an integer function to assign an area to the bus of a given number:
`ToIntFunction<Integer> busToControlArea`

## Load flow
### Improve loadflow run parameters
A new method has been added to the loadflow provider API: `LoadFlowProvider.run(Network, String, LoadFlowRunParameters)`. You should implement it if you are maintaining a loadflow model.
The new `LoadFlowRunParameters` class gathers all the values that were previously used as other parameters in the `run` method.


## Dynamic simulation
### DynamicSimulationResult deprecation removal
Remove `DynamicSimulationResult.isOk`, and use `DynamicSimulationResult.Status` instead.

## Security analysis
### Default security analysis removal
The `com.powsybl:powsybl-security-analysis-default` artifact was removed. It contained a non-performant security analysis implementation.
If you used it, you should now use another implementation. PowSyBl provides 2 of them:
- [powsybl-open-loadflow](https://github.com/powsybl/powsybl-open-loadflow), for static security analyses; 
- [powsybl-dynawo](https://github.com/powsybl/powsybl-dynawo), for dynamic security analyses.

You can find details on the configuration of each of them in their documentation pages ([powsybl-open-loadflow](https://powsybl.readthedocs.io/projects/powsybl-open-loadflow/en/stable/security/parameters.html) / [powsybl-dynawo](https://powsybl.readthedocs.io/projects/powsybl-dynawo/en/stable/security_analysis/configuration.html)).


## Sensitivity analysis
### Sensitivity analysis' default variant change
This is not really a breaking change, but users should be aware that previously, the sensitivity analysis was run by default on the initial variant. Now, it is run on the current variant. In most of the cases, this change has no impact as the sensitivity analysis is run on a network with a single variant.

### Sensitivity analysis run parameters
A new method has been added to the sensitivity analysis provider API: `SensitivityAnalysisProvider.run(Network, String, SensitivityFactorReader, SensitivityResultWriter, SensitivityAnalysisRunParameters)`. You should implement it if you are maintaining a sensitivity analysis model.
The new `SensitivityAnalysisRunParameters` class gathers all the values that were previously used as other parameters in the `run` method.


## Removed deprecated classes and methods
The following deprecated classes have been removed:

|Class|Package|
|-------|------------|
|`ZipHelper`|powsybl-commons|
|`AbstractMultiVariantConnectableExtension`|powsybl-iidm-impl|

The following deprecated methods have been removed:

|Method|Class|Package|
|----------|-------|------------|
|`find`|TerminalMapping|powsybl-cgmes-conversion|
|`moduleExists`|ModuleConfigRepository|powsybl-commons|
|`getTimeout`|SimpleCommand|powsybl-computation|
|`getTimeout`|SimpleCommandImpl|powsybl-computation|
|`checkValidity`|Contingency|powsybl-contingency-api|
|`getP0`|Battery|powsybl-iidm-api|
|`setP0`|Battery|powsybl-iidm-api|
|`getQ0`|Battery|powsybl-iidm-api|
|`setQ0`|Battery|powsybl-iidm-api|
|`setP0`|BatteryAdder|powsybl-iidm-api|
|`setQ0`|BatteryAdder|powsybl-iidm-api|
|`importData`|Importer|powsybl-iidm-api|
|`isTieLine`|Line|powsybl-iidm-api|
|`create`|NetworkFactory|powsybl-iidm-api|
|`withBbs1`|CreateBranchFeederBaysBuilder|powsybl-iidm-modification|
|`withBbsId2`|CreateBranchFeederBaysBuilder|powsybl-iidm-modification|
|`getBbsId1`|CreateCouplingDevice|powsybl-iidm-modification|
|`getBbsId2`|CreateCouplingDevice|powsybl-iidm-modification|
|`withBusbarSectionId1`|CreateCouplingDeviceBuilder|powsybl-iidm-modification|
|`withBusbarSectionId2`|CreateCouplingDeviceBuilder|powsybl-iidm-modification|
|`withBbsId`|CreateFeederBayBuilder|powsybl-iidm-modification|
|`setExtensionsWriter`|NetworkSerializerContext|powsybl-iidm-serde|
|`createWithCurrentLimits`|EurostagTutorialExample1Factory|powsybl-iidm-test|
|`isNoGeneratorReactiveLimits`|LoadFlowParameters|powsybl-loadflow-api|
|`setNoGeneratorReactiveLimits`|LoadFlowParameters|powsybl-loadflow-api|
|`isSimulShunt`|LoadFlowParameters|powsybl-loadflow-api|
|`setSimulShunt`|LoadFlowParameters|powsybl-loadflow-api|
|`getValue`|DenseMatrix|powsybl-math|
|`onValue`|Matrix|powsybl-math|
|`getM`|Matrix|powsybl-math|
|`getN`|Matrix|powsybl-math|
|`setValue`|Matrix|powsybl-math|
|`addValue`|Matrix|powsybl-math|
|`isWithVoltageMap`|ShortCircuitParameters|powsybl-shortcircuit-api|
|`setWithVoltageMap`|ShortCircuitParameters|powsybl-shortcircuit-api|

The following methods also have been removed:

|Method|Class|Package|
|----------|-------|------------|
|`timeout`|SimpleCommandBuilder|powsybl-computation|
|`SimpleCommandImpl(String, String, Function, int, List, List)`|SimpleCommandImpl|powsybl-computation|

*Note: a new constructor without the `timeout` parameter has been added to `SimpleCommandImpl`*.

<br/>





# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers

## AC/DC converters have TerminalNumber

If you defined your own IIDM implementation:
- API changes **not** related to the beta status of the DC detailed modeling
  - you should *implement* the following methods:
    - in your `Terminal` implementations:
      - `TerminalNumber getTerminalNumber()`
  - you should *modify* the following methods:
    - in your `TopologyVisitor` implementation:
      - `void visitAcDcConverter(AcDcConverter<?> converter, TwoSides side)` signature changed to `void visitAcDcConverter(AcDcConverter<?> converter, TerminalNumber terminalNumber)`
- API changes related to the beta status of the DC detailed modeling
  - you should *modify* the following methods:
    - in your `AcDcConverter` implementation:
      - `TwoSides getSide(Terminal terminal)` signature changed to `TerminalNumber getTerminalNumber(Terminal terminal)`
      - `Terminal getTerminal(TwoSides side)` signature changed to `Optional<Terminal> getTerminal(TerminalNumber terminalNumber)`
      - `TwoSides getSide(DcTerminal dcTerminal)` signature changed to `TerminalNumber getTerminalNumber(DcTerminal dcTerminal)`
      - `DcTerminal getDcTerminal(TwoSides side)` signature changed to `DcTerminal getDcTerminal(TerminalNumber terminalNumber)`


## DC detailed model topology processing

Custom IIDM implementations' maintainers should:
- write their own implementations of `DcBus` and `AbstractDcComponent`;
- implement the following methods:
  - in `DcNode` implementations:
    - `double getV();`
    - `DcNode setV(double v);`
    - `DcBus getDcBus();`
    - `int getDcTerminalCount();`
    - `List<DcTerminal> getDcTerminals();`
    - `Stream<DcTerminal> getDcTerminalStream();`
    - `int getConnectedDcTerminalCount();`
    - `List<DcTerminal> getConnectedDcTerminals();`
    - `Stream<DcTerminal> getConnectedDcTerminalStream();`
    - `Iterable<DcGround> getDcGrounds();`
    - `Stream<DcGround> getDcGroundStream();`
    - `Iterable<DcLine> getDcLines();`
    - `Stream<DcLine> getDcLineStream();`
    - `Iterable<LineCommutatedConverter> getLineCommutatedConverters();`
    - `Stream<LineCommutatedConverter> getLineCommutatedConverterStream();`
    - `Iterable<VoltageSourceConverter> getVoltageSourceConverters();`
    - `Stream<VoltageSourceConverter> getVoltageSourceConverterStream();`
    - `void visitConnectedEquipments(DcTopologyVisitor visitor);`
    - `void visitConnectedOrConnectableEquipments(DcTopologyVisitor visitor);`
  - in `DcTerminal` implementations:
    - `DcBus getDcBus();`
  - in `Network` implementations:
    - `Collection<Component> getDcComponents();`
    - `DcBus getDcBus(String id);`
    - `Iterable<DcBus> getDcBuses();`
    - `Stream<DcBus> getDcBusStream();`
    - `int getDcBusCount();`



## More restrictive ThreeWindingsTransformerAdder checks

While it was possible before, checks on the 3WT legs now have to be done during the construction of the 3WT (in the `ThreeWindingsTransformerAdder.add()` method) and not during the construction of the legs.


<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

## Loadflow
### Loadflow API deprecated methods

Some methods have been deprecated in the loadflow API. Users should switch to the new API:
| Deprecated method | New method |
|----------------------------|------------------|
|`runAsync(Network, String, ComputationManager, LoadFlowParameters, ReportNode)`|`runAsync(Network, String, LoadFlowRunParameters)`|
|`runAsync(Network, String, ComputationManager, LoadFlowParameters)`|`runAsync(Network, String, LoadFlowRunParameters)`|
|`runAsync(Network, ComputationManager, LoadFlowParameters)`|`runAsync(Network, LoadFlowRunParameters)`|
|`run(Network, String, ComputationManager, LoadFlowParameters, ReportNode)`|`run(Network, String, LoadFlowRunParameters)`|
|`run(Network, String, ComputationManager, LoadFlowParameters)`|`run(Network, String, LoadFlowRunParameters)`|
|`run(Network, ComputationManager, LoadFlowParameters)`|`run(Network, LoadFlowRunParameters)`|

*Nota: this change has to be done for the `LoadFlow.Runner` methods and for the `LoadFlow` static methods.*

The `run` method of the the `LoadFlowProvider` has also been modified. The method `run(Network, ComputationManager, String, LoadFlowParameters, ReportNode)` has been deprecated in favor of `run(Network, String, LoadFlowRunParameters)`.

The new `LoadFlowRunParameters` class gathers all the values that were previously used as other parameters in the `run` methods.


## Sensitivity analysis
### Sensitivity analysis API deprecated methods

The `run` and `runAsync` methods in the sensitivity analysis API have been updated: methods with parameters  `List<Contingency>`, `List<SensitivityVariableSet>`, `SensitivityAnalysisParameters`, `ComputationManager` and/or `ReportNode` have been deprecated in favor of their equivalent using `SensitivityAnalysisRunParameters` (this new class gathers all the values previously used as arguments of the `run` methods).
Users should switch to the new API:

*Nota: this change has to be done for the `SensitivityAnalysis.Runner` methods and for the `SensitivityAnalysis` static methods.*