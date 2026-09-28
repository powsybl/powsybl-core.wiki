# Features

## Low loading limits serialization

The low loading limits that were introduced in powsybl-core 7.3.0 are now serialized in IIDM 1.18.  
To distinguish between the low and the high loading limits, the detection kind is now serialized for all the loading limits.

### Examples in XIIDM
#### High limits
```xml
<iidm:operationalLimitsGroup1 id="DEFAULT">
    <iidm:currentLimits detectionKind="HIGH" permanentLimit="350.0">
        <iidm:temporaryLimit name="20'" acceptableDuration="1200" value="370.0"/>
        <iidm:temporaryLimit name="10'" acceptableDuration="600" value="380.0"/>
    </iidm:currentLimits>
</iidm:operationalLimitsGroup1>
```
#### Low limits
```xml
<iidm:operationalLimitsGroup1 id="DEFAULT">
    <iidm:currentLimits detectionKind="LOW">
        <iidm:temporaryLimit name="20'" acceptableDuration="1200" value="500.0"/>
        <iidm:temporaryLimit name="10'" acceptableDuration="600" value="700.0"/>
    </iidm:currentLimits>
</iidm:operationalLimitsGroup1>

```


## `equivalent` attribute for `Connectable`s

IIDM 1.18 introduces a new `equivalent` attribute for every `Connectable`. It indicates whether the `Connectable` is an equivalent, for instance from a network reduction. By default, it is set to `false` and in that case, it is not exported in the X/J/BIIDM file

### Example in XIIDM
```xml
<iidm:load id="L1" equivalent="true" loadType="UNDEFINED" p0="50.0" q0="25.0" node="1"/>
```


## Voltage regulation

The voltage regulation modeling was refactored in powsybl-core 7.4.0 (see [here](https://powsybl.readthedocs.io/projects/powsybl-core/en/v7.4.0-rc1/grid_model/additional.html#voltage-regulation) for more details).  
The IIDM serialization was changed in its 1.18 version to respect this new modeling.

### Examples in IIDM

#### Generator in local voltage regulation
```xml
<iidm:generator id="GEN" energySource="OTHER" minP="-9999.99" maxP="9999.99" targetP="607.0" localTargetV="24.5" localTargetQ="301.0" bus="NGEN" connectableBus="NGEN" p="-605.0" q="-225.0">
    <iidm:voltageRegulation mode="VOLTAGE" regulating="true"/>
</iidm:generator>
```

#### Battery in remote voltage regulation
The "voltageRegulation" element defines a regulating terminal:
```xml
<iidm:battery id="BAT2" targetP="100.0" localTargetQ="200.0" minP="-200.0" maxP="200.0" bus="NBAT" connectableBus="NBAT" p="-605.0" q="-225.0">
    <iidm:voltageRegulation targetValue="100.0" mode="VOLTAGE" regulating="true">
        <iidm:terminalRef id="GEN"/>
    </iidm:voltageRegulation>
</iidm:battery>
```

#### Generator in remote reactive power regulation
In previous powsybl-core versions (prior to 7.4.0), an extension (`RemoteReactivePowerControl`) was needed to model this case.
Starting from powsybl-7.4.0, this case is directly modeled via the `VoltageRegulation` object. Its serialization is thus very close to the serialization of other voltage regulation modes.

```xml
<iidm:generator id="G" energySource="OTHER" minP="0.0" maxP="200.0" targetP="100.0" localTargetV="400.0" localTargetQ="100.0" bus="B1" connectableBus="B1">
    <iidm:voltageRegulation targetValue="123.0" mode="REACTIVE_POWER" regulating="true">
        <iidm:terminalRef id="L12" side="TWO"/>
    </iidm:voltageRegulation>
</iidm:generator>
```
