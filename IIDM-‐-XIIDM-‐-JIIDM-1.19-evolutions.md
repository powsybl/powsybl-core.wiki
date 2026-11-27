# Renaming
## Condensers
A generator that **may** behave as a condenser was previously identified with its `isCondenser` attribute set to `true`. This naming is confusing as it may let user think it describes a generator that is a pure synchronous condenser that can't produce or consume active power.

To be clearer, the attribute was renamed `hasCondenserCapability`.

<br/>

Therefore, the following cases should be modeled as follow:

* Generator that can behave as a generator or condenser (or motor), currently operating as a generator:
  - `hasCondenserCapability = true`
  - `targetP > 0`

* Generator that can behave as a generator or condenser (or motor), currently operating as a synchronous condenser:
  - `hasCondenserCapability = true`
  - `targetP = 0`
  - `VoltageRegulation != null`
  - `VoltageRegulation.isRegulating = true`

* Generator that can behave as a generator or condenser (or motor), currently turned off:
  - `hasCondenserCapability = true`
  - `targetP = 0`
  - `VoltageRegulation != null`
  - `VoltageRegulation.isRegulating = false`

* Generator that can't behave as a synchronous condenser
  - `hasCondenserCapability = false`

* Generator that is a pure synchronous condenser
  - `hasCondenserCapability = true`
  - `minP = maxP = 0`
  - `VoltageRegulation != null`
  - `VoltageRegulation.isRegulating = true`

## Refactoring of the voltage regulation handling in the BoundaryLine.Generation

Following the voltage regulation refactoring started in the IIDM 1.18, the generation part of the boundary lines was refactored to use the same format as the other regulating equipments. As a consequence:
- `generationTargetV` was renamed `generationLocalTargetV`
- `generationVoltageRegulationOn` was removed
- a `VoltageRegulation` object is now used to gather the regulation data.


### Example in XIIDM
Boundary line in voltage regulation
#### Previously (IIDM < 1.19)
```xml
<iidm:boundaryLine id="BL" p0="50.0" q0="30.0" r="10.0" x="1.0" g="1.0E-4" b="1.0E-5" generationMinP="0.0"
                   generationMaxP="900.0" generationVoltageRegulationOn="true" generationTargetP="440.0"
                   generationTargetV="101.0" bus="BUS" connectableBus="BUS" selectedOperationalLimitsGroupIds="DEFAULT">
</iidm:boundaryLine>
```

#### Now (IIDM 1.19)
```xml
<iidm:boundaryLine id="BL" p0="50.0" q0="30.0" r="10.0" x="1.0" g="1.0E-4" b="1.0E-5" generationMinP="0.0"
                   generationMaxP="900.0" generationTargetP="440.0"
                   generationLocalTargetV="101.0" bus="BUS" connectableBus="BUS" selectedOperationalLimitsGroupIds="DEFAULT">
    <iidm:voltageRegulation mode="VOLTAGE" regulating="true"/>
</iidm:boundaryLine>
```



# Features
## Reactive limits defined by a volume
Generators, boundary lines, batteries, ... can have reactive limits. With the previous IIDM versions, these reactive limits could only be of two types: 
- `MinMaxReactiveLimits`: determined by a minQ and maxQ
- `ReactiveCapabilityCurve`: determined by a minQ and maxQ per given P (active power)

The IIDM v1.19 allows the serialization of a third type of reactive limits:
- `ReactiveCapabilityShape`: determined by a list of planes defining a 3D (P, Q, U) volume.

Each plane is described by an equation `coeffU * u + coeffP * p + coeffQ * q < OR > rhs`

>[!NOTE]
> Note that this is still a beta feature.

### Example in XIIDM
```xml
<iidm:battery id="B1" targetP="100.0" localTargetQ="50.0" minP="-9999.0" maxP="9999.0" bus="B" connectableBus="B">
    <iidm:reactiveCapabilityShape>
        <iidm:plane coeffU="5.0" coeffP="1.0" coeffQ="1.0" rhs="10.0" isGreaterOrEqual="true"/>
        <iidm:plane coeffU="10.0" coeffP="-10.0" coeffQ="1.0" rhs="20.0" isGreaterOrEqual="false"/>
        <iidm:plane coeffU="20.0" coeffP="-20.0" coeffQ="1.0" rhs="-20.0" isGreaterOrEqual="true"/>
        <!-- ... -->
    </iidm:reactiveCapabilityShape>
</iidm:battery>
```

## "Reactive power per active power" voltage regulation mode
In addition to the already existing ones, a new voltage `RegulationMode` is supported:
- `REACTIVE_POWER_PER_ACTIVE_POWER`

It corresponds to production units where the reactive power output is regulated as a fixed proportion of the active power output. This typically happens for photovoltaic units on the distribution network.

This new regulation mode is allowed only for the following `VoltageRegulationHolder` types:
- `Generator`
- `Battery`

When that mode is selected:
- the `VoltageRegulation.slope` attribute is mandatory
- the attributes `terminal`, `targetValue` and `targetDeadband` become irrelevant because the regulation is local, calculated from the `slope` and `targetP` attributes, and continuous
- the attribute `regulating` is still useful to determine whether the production unit regulation is active or not.

### Example in XIIDM
Battery regulating in reactive power per active power, with a target P of 100MW and a slope of 0.3:
```xml
<iidm:battery id="battery" targetP="100.0" localTargetQ="0.0" minP="12.0" maxP="120.0" bus="NBAT" connectableBus="NBAT">
    <iidm:voltageRegulation mode="REACTIVE_POWER_PER_ACTIVE_POWER" regulating="true" slope="0.3"/>
</iidm:battery>
```

## DC limits
The IIDM version 1.19 introduces limits on DC equipment:
- `DcNode`: optional `lowVoltageLimit` / `highVoltageLimit` (kV). They bound the voltage magnitude |V|, so the same values apply to both poles.
- `DcLine`: optional `permanentCurrentLimit` (A) on |I|. It is a plain attribute: no limit groups and no temporary limits.
- `AcDcConverter`: `minP` / `maxP` are now serialized.

### Examples in XIIDM
**DC node with low and high voltage limits**
```xml
<iidm:dcNode id="dcNodeWithSolvedV" name="A DC Node with solved V" nominalV="500.0" lowVoltageLimit="480.0" highVoltageLimit="520.0" v="498.0"/>
```

**DC line with a permanent current limit**
```xml
<iidm:dcLine id="dcLineWithSolvedV" dcNode1="dcNode1" dcNode2="dcNode2" r="4.0" permanentCurrentLimit="2106.0" connected1="true" connected2="true" dcP1="100.0" dcI1="200.0" dcP2="-98.0" dcI2="-195.0"/>
```

