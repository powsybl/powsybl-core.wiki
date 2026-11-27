# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM
### IIDM 1.19
#### Adaptations for IIDM 1.19
Downstream projects should:

- Check in their versionable extensions' serializers/deserializers (classes extending `AbstractVersionableNetworkExtensionSerDe`) that a `SerDeVersion` value support the new version (1.19) (usually, at least a `SerDeVersion` has its `maxIidmVersionExcluded` attribute set to `null`);

- Upgrade the version in their XIIDM / JIIDM unit test files corresponding to the current version:
    - For ".xiidm" or ".xml" files: replace:
        - `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_18"` with `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_19"`;
        - `xmlns:iidm="http://www.powsybl.org/schema/iidm/equipment/1_18"` with `xmlns:iidm="http://www.powsybl.org/schema/iidm/equipment/1_19"`;

    - For ".json" or ".jiidm" files: replace `"version" : "1.18"` with `"version" : "1.19"`.

#### Condensers
The following methods were renamed:
- in `Generator` / `GeneratorImpl`:
  - `isCondenser()` becomes `hasCondenserCapability()`
- in `GeneratorAdder` / `GeneratorAdderImpl`:
  - `setCondenser(boolean isCondenser)` becomes `setCondenserCapability(boolean hasCondenserCapability)`

### In-memory implementation

#### Reactive capability shape: renaming of the coefficients of the planes

| Before | After | Quantity |
|---|---|---|
| `alpha` / `getAlpha()` | `coeffU` / `getCoeffU()` | voltage U |
| `beta` / `getBeta()` | `coeffP` / `getCoeffP()` | active power P |
| `delta` / `getDelta()` | `coeffQ` / `getCoeffQ()` | reactive power Q |
| `gamma` / `getGamma()` | `rhs` / `getRhs()` | right hand side of the inequality |

These coefficients have no setter. They are given to `ReactiveCapabilityShapeAdder.addPlane` and to `ReactiveCapabilityShapePlane.lessOrEqual` / `greaterOrEqual`, whose parameters are renamed accordingly:

```java
// before
addPlane(double alpha, double beta, double delta, boolean isGreaterOrEqual, double gamma)
// after
addPlane(double coeffU, double coeffP, double coeffQ, boolean isGreaterOrEqual, double rhs)
```

### Extensions
#### Phase to phase loads extension
A new `PhaseToPhaseLoads` extension has been added. Custom implementations of IIDM now have to implement it too.

## AMPL
### AMPL format v4
By default, the AMPL exported follows the new v4 format.
It introduces the following elements:
- In generator and battery tables:
  - The minimum and maximum reactive power at target active power;
  - A boolean indicating if the generator or battery is regulating and if its regulation mode is `REACTIVE_POWER_PER_ACTIVE_POWER`;
  - The slope of the reactive power per active power regulation mode.
- In VSC converter station tables, the minimum and maximum reactive power at target active power.

If you still wants to export AMPL files in an older format, you can configure it via the `iidm.export.ampl.export-version` option in your configuration (example with the 1.3 version).

```
AmplExporter exporter;
// ...
Properties properties = new Properties();
properties.put("iidm.export.ampl.export-version", "1.3");
exporter.export(network, properties, dataSource);
```

## CGMES

### Refactoring of the regulating control mapping at import
Renamed constant `CgmesNames.VOLTAGE_TAG` in `CgmesNames.VOLTAGE`.

Removal of public classes:
- `RegulatingControlMappingForGenerators`
- `RegulatingControlMappingForShuntCompensators`
- `RegulatingControlMappingForStaticVarCompensators`
- `RegulatingControlMappingForTransformers`
- `RegulatingControlMappingForVscConverterStation`
and the corresponding accessors of the instances created in `RegulatingControlMapping`:
- `forGenerators()`
- `forShuntCompensators()`
- `forStaticVarCompensators()`
- `forTransformers()`
- `forVscConverters()`

Removal of inner public class `RegulatingControl`, it has been replaced by a public record `RegulatingControl` in `RegulatingControlMapping`.

Removal of inner public classes `CgmesRegulatingControl`, `CgmesRegulatingControlRatio`, `CgmesRegulatingControlPhase` in `RegulatingControlMappingForTransformers`. Use public record `RegulatingControl` in `RegulatingControlMapping` instead.

Removal of public method: `getRegulatingControlId(PropertyBag p)` in `RegulatingControlMappingForTransformers`. Use instead:
```java
p.getId(TAP_CHANGER_CONTROL)
```
Removal of public method: `getRegulating(String controlId)` in `RegulatingControlMappingForTransformers`. Use instead:
```java
controlId != null
```

## UCTE
### Transformers' nominal power valid values and access

This version changes the way the nominal power is stored in transformers. Unfortunately, `TwoWindingTransformer` doesn't define a `getNominalPower` method that we could modify.

Negative transformer nominal power values are now rejected (by underlying IIDM validation).

A breaking change is indeed to be considered for all downstream applications that do _both_ of the following:
- Work on older serialized IIDM networks imported from UCTE sources and having nominal power stored in the `nomimalPower` transformer property.
- Use the nominal power of two-winding transformers, retrieving it with the property `nomimalPower` (sic).

Users retrieving the nominal power of a two-winding transformer imported from an UCTE source via its `nomimalPower` property shoud now retrieve it via the `twoWindingsTransformer.getRatedS()` method.


### Naming Strategy

- `NamingStrategy.initializeNetwork(Network)` is replaced by `initializeNetwork(Network, ReportNode)`. Update custom naming strategies accordingly; callers without a report node can pass `ReportNode.NO_OP`.
- With the `Counter` naming strategy, every substation must now have a country supported by UCTE-DEF, otherwise the export fails with a `UcteException`. Before, this was only checked for substations whose buses needed a generated node code.

## Sensitivity analysis results API enhancements
### Sensitivity analysis providers (callers of `SensitivityResultWriter`)

- `writeStateStatus(int contingencyIndex, int operatorStrategyIndex, SensitivityAnalysisResult.Status status)` has been removed. Call the new method once per state and per component on which a load flow was run:
  ```java
  writeStateStatus(int contingencyIndex, int operatorStrategyIndex,
                   int connectedComponentNum, int synchronousComponentNum,
                   LoadFlowResult.ComponentResult.Status status, String statusText)
  ```
  For a provider that handles a single component, the old statuses map as follows:

  | Old `SensitivityAnalysisResult.Status` | New call |
  |---|---|
  | `SUCCESS` | `status = CONVERGED`, component numbers of the computed component (e.g. `0, 0`) |
  | `FAILURE` | `status = FAILED` (or `MAX_ITERATION_REACHED` / `SOLVER_FAILED` when known), `statusText` = failure reason |
  | `NO_IMPACT` | `status = NO_CALCULATION`, `connectedComponentNum = -1`, `synchronousComponentNum = -1` |

  `statusText` must not be `null`; use `""` when there is nothing to report.
- Call `resultWriter.computationComplete()` once, at the end of a computation that was not interrupted. If it is not called, the result is flagged as incomplete (`isComputationComplete() == false`, `"computationComplete": false` in JSON).
- On interruption, stop writing and do not call `computationComplete()`.

### Custom `SensitivityResultWriter` implementations

- Replace the `writeStateStatus(int, int, SensitivityAnalysisResult.Status)` override with the new `writeStateStatus(int, int, int, int, LoadFlowResult.ComponentResult.Status, String)` signature. It can be called several times for the same state, once per component.
- Implement `computationComplete()` and `isComputationComplete()`, typically with a `boolean` field initialized to `false` and set to `true` in `computationComplete()`.
- The built-in writers (`SensitivityResultModelWriter`, `SensitivityResultJsonWriter`, `SensitivityResultCsvWriter`) have already been updated.

### Consumers of `SensitivityAnalysisResult`

- `SensitivityAnalysisResult.SensitivityStateStatus` has been moved to `com.powsybl.sensitivity.SensitivityStateStatus`: update the imports.
- The following have been removed:

  | Removed | Replacement |
  |---|---|
  | `SensitivityAnalysisResult.Status` | `LoadFlowResult.ComponentResult.Status`, per component |
  | `SensitivityAnalysisResult.getStateStatus(SensitivityState)` | `SensitivityAnalysisResult.getStateComponentStatuses(SensitivityState)` |
  | `SensitivityStateStatus.getStatus()` | `SensitivityStateStatus.getComponentsLoadFlowStatusList()` |
  | `new SensitivityStateStatus(SensitivityState, Status)` | `new SensitivityStateStatus(SensitivityState, List<SensitivityStateStatus.ComponentStatus>)` |
  | `new SensitivityAnalysisResult(factors, stateStatuses, contingencyIds, operatorStrategyIds, values)` | `new SensitivityAnalysisResult(factors, stateStatuses, contingencyIds, operatorStrategyIds, values, computationComplete)` |
  | `SensitivityStateStatus.writeJson(...)` / `parseJson(...)` | `SensitivityStateStatusJsonSerializer.writeJson(...)` / `SensitivityStateStatusJsonDeserializer.parseJson(...)` |

  To get the old single status of a state, aggregate its component statuses. For example: `SUCCESS` if all are `CONVERGED`, `NO_IMPACT` if all are `NO_CALCULATION`, `FAILURE` otherwise.
- Check `SensitivityAnalysisResult.isComputationComplete()` before relying on a result read from a file: when it is `false`, the computation was interrupted and the result only contains partial values and statuses.

### Serialized results

- JSON results are now written in version 1.3. Tools parsing the JSON directly must read `stateStatus[].componentStatuses[]` (`loadFlowStatus`, `loadFlowStatusText`, `numCC`, `numSC`) instead of `stateStatus[].status`, and can read the new top-level `computationComplete` field.
- JSON results in versions 1.0 to 1.2 are still readable. Each legacy status becomes a single component status:
  - `SUCCESS` → `CONVERGED` on component `0/0`
  - `FAILURE` → `FAILED` on component `0/0`
  - `NO_IMPACT` → `NO_CALCULATION` on component `-1/-1`
- Tools parsing the CSV status output must handle the new columns (see above).

## Shortcircuit API

### New equivalent resistance and reactance added to fault results.

#### `FaultResult` interface
`FaultResult` has two new abstract methods:
- `double getEquivalentR()`: the positive-sequence equivalent resistance of the network seen from the fault (Ohm)
- `double getEquivalentX()`: the positive-sequence equivalent reactance of the network seen from the fault (Ohm)

If you implement `FaultResult` directly, you must add these two methods. Return `Double.NaN` if your implementation does not compute these values.
Classes that extend `MagnitudeFaultResult` or `FortescueFaultResult` need no change.

`FortescueFaultResult` also has `getEquivalentRZero()` and `getEquivalentXZero()` (zero-sequence equivalent resistance and reactance).

The existing `MagnitudeFaultResult` and `FortescueFaultResult` constructors are unchanged, and they set the equivalent values to `Double.NaN`.
To fill these values, use the new constructors:
- `MagnitudeFaultResult(..., equivalentR, equivalentX)`
- `FortescueFaultResult(..., equivalentR, equivalentX, equivalentRZero, equivalentXZero)`

#### JSON result format
The short-circuit analysis result JSON version goes from `1.6` to `1.7`. Fault results now carry the optional fields `equivalentR` and `equivalentX`, and Fortescue fault results also carry `equivalentRZero` and `equivalentXZero`. Fields whose value is `NaN` are not written.
- Files in versions up to `1.6` can still be read. The equivalent values are then `Double.NaN`.
- Files in version `1.7` cannot be read by earlier PowSyBl versions.

## Security analysis
### DC limits
- Security analysis providers that use `checkAll` / `checkAllDc` may now get violations on DC equipment. The new methods on `LimitViolationDetector` have default implementations.
- Since DC equipments are not located on voltage levels, the violations on them don't have a VoltageLevel. Hence these methods of `LimitViolationHelper` may now return `null`:
  - `getVoltageLevelId(LimitViolation, Network)`
  - `getNominalVoltage(LimitViolation, Network)`
- `LimitViolation`s with the "CURRENT" type may be created if current violations are detected on `DcLine`s, as a consequence, when the type is "CURRENT":
  - `LimitViolation.getSubjectId()` may not return the id of a `Branch` (a `DcLine` is not a Branch)
  - `LimitViolation.getSide()` may return `null` (it was already permitted by the API, but in practice it was never the case) 
  - `LimitViolation.getSideAsTwoSides()` may throw an exception (when `LimitViolation.getSide()` returns `null`)





<br/>

# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers


## IIDM
### Generators' condenser capability

The custom IIDM implementations' maintainers must rename the changed methods (see the [breaking change section](#Condensers)) and implement the following one in their `Generator` implementations:
- `Generator setCondenserCapability(boolean hasCondenserCapability);`

### Limits on DC equipment
`Network` implementations other than `iidm-impl` must implement the new getters and setters of `DcNode`, `DcNodeAdder`, `DcLine` and `DcLineAdder`:
- `DcLine`:
  - `double getPermanentCurrentLimit()`
  - `DcLine setPermanentCurrentLimit(double permanentCurrentLimit)`
- `DcNode`:
  - `double getLowVoltageLimit()`
  - `double getHighVoltageLimit()`
  - `DcNode setLowVoltageLimit(double lowVoltageLimit)`
  - `DcNode setHighVoltageLimit(double highVoltageLimit)`
- `DcLineAdder`:
  - `DcLineAdder setPermanentCurrentLimit(double permanentCurrentLimit)`
- `DcNodeAdder`:
  - `DcNodeAdder setLowVoltageLimit(double lowVoltageLimit)`
  - `DcNodeAdder setHighVoltageLimit(double highVoltageLimit)`

### IIDM update notifications

#### 1. `Network.setCaseDate` / `Network.setForecastDistance`

These setters must now call `NetworkListener.onUpdate` (an `UpdateNetworkEvent`):

| Setter | Attribute | Variant id | Old / new value |
|---|---|---|---|
| `setCaseDate(ZonedDateTime)` | `"caseDate"` | `null` (not variant-dependent) | previous / new `ZonedDateTime` |
| `setForecastDistance(int)` | `"forecastDistance"` | `null` (not variant-dependent) | previous / new `Integer` |

- The event's identifiable is the network the setter was called on. For a subnetwork, that is the subnetwork, not the root network.
- Send no event when the value did not change. Equality is `Objects.equals`, so for `ZonedDateTime` a change of time zone alone (same instant, different offset) does send an event. Listeners decide whether that matters to them.
- Validate before changing anything. A rejected value must leave the state unchanged and send no event.
- Do not send these events while the network or a subnetwork is being built, for example when the case date is set at creation time. `iidm-impl` uses a separate `initCaseDate` for this; it is not part of the API.

#### 2. `ActivePowerControl` extension

In previous releases, only `setParticipate` and `setDroop` notified listeners. Every setter must now call `NetworkListener.onExtensionUpdate`:

| Setter | Attribute | Status |
|---|---|---|
| `setParticipate(boolean)` | `"participate"` | already notified |
| `setDroop(double)` | `"droop"` | already notified (comparison fixed, see below) |
| `setParticipationFactor(double)` | `"participationFactor"` | **new** |
| `setMinTargetP(double)` | `"minTargetP"` | **new** |
| `setMaxTargetP(double)` | `"maxTargetP"` | **new** |

- Extension name: `"activePowerControl"`. Variant id: the current working variant id.
- Old and new values are the **stored** values, `Double.NaN` when unset. They are **not** the values `getMinTargetP()` / `getMaxTargetP()` return after limiting them to the generator's or battery's `minP`/`maxP`. Example: the stored `maxTargetP` is 180 and the generator's `maxP` is later lowered to 150. A later `setMaxTargetP(130)` reports `180 -> 130`, not `150 -> 130`.
- Send no event when the value did not change. Compare doubles with `Double.compare(old, new) != 0`, so NaN -> NaN counts as unchanged.
- In `setMinTargetP` / `setMaxTargetP`, run all checks before changing anything: the value must be within the injection's `[minP, maxP]` (checked first), then `minTargetP <= maxTargetP`. If either check fails, the method throws `PowsyblException` and sends no event.


<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

## IIDM

