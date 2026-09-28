> [!NOTE]
> **This page will be reformatted soon to be more user friendly.**

The voltage regulation was refactored to be consistent between the different network elements (generators, batteries, shunt compensators, ...).  
Each one of these elements now have an inner `VoltageRegulation` object that holds its voltage regulation informations. The new modeling is describe [in this section](https://github.com/powsybl/powsybl-core/wiki/Migration-guide-v7.4.0).  

A lot of the existing methods still exist for compatibility but are now deprecated.  

<br>

<br>


The two `StaticVarCompensator.RegulationMode` and `RatioTapChanger.RegulationMode` were replaced by `RegulationMode`.

<br>

The following extensions cannot be used anymore:
- `VoltageRegulation`
- `RemoteReactivePowerControl`
- `VoltagePerReactivePowerControl`

As a consequence, the following class were removed:
- `VoltageRegulationImpl`
- `VoltageRegulationAdder`
- `VoltageRegulationAdderImpl`
- `VoltageRegulationAdderImplProvider`
- `RemoteReactivePowerControlImpl`
- `RemoteReactivePowerControlAdder`
- `RemoteReactivePowerControlAdderImpl`
- `RemoteReactivePowerControlAdderImplProvider`
- `VoltagePerReactivePowerControlImpl`
- `VoltagePerReactivePowerControlAdder`
- `VoltagePerReactivePowerControlAdderImpl`
- `VoltagePerReactivePowerControlAdderImplProvider`
- `AbstractVoltagePerReactivePowerControlTest` (part of the TCK)

Here are some generic examples to set the voltageRegulation:
Remote voltage regulation
```java
voltageRegulationHolderAdder
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTerminal(remoteTerminal)
        .withTargetValue(200)
        .add()
    .add();
```
Remote voltage regulation with local target V and Q
```java
voltageRegulationHolderAdder
    .setLocalTargetV(20)
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTerminal(remoteTerminal)
        .withTargetValue(200)
        .add()
    .add();
```

The new way to set a battery in voltage regulation is:
```java
battery.newVoltageRegulation()
    .withMode(RegulationMode.VOLTAGE)
    .withRegulating(true)
    .withTerminal(remoteTerminal)
    .withTargetValue(200)
    .build();
```

The new way to set a generator in remote reactive power regulation is:
```java
generator.newVoltageRegulation()
    .withMode(RegulationMode.REACTIVE_POWER)
    .withRegulating(true)
    .withTerminal(remoteTerminal)
    .withTargetValue(100)
    .build();
```

The new way to set a static var compensator `vsc` in voltage per reactive power regulation is:
```java
svc.newVoltageRegulation()
    .withMode(RegulationMode.VOLTAGE_PER_REACTIVE_POWER)
    .withSlope(0.3)
    .build();
```

Note that it is still possible:
- to import an IIDM v1.17 or less network file having `VoltageRegulation`, `RemoteReactivePowerControl` or `VoltagePerReactivePowerControl`. In that case, the data inside this old extension will be loaded in the voltage regulation object of the battery, the generator or the static var compensators.
- to export a network having battery in voltage regulation, generator in remote reactive power regulation or static var compensators in voltage per reactive power regulation in IIDM v1.17 or less. In that case, the resulting file will contain `VoltageRegulation`, `RemoteReactivePowerControl` or `VoltagePerReactivePowerControl` extensions.

**Load flow validation**
The format of the load flow validation result file containing the generators has been changed in verbose mode:
 - the `voltageRegulatorOn` column was replaced by 2 new columns: `regulationMode` and `regulating`
 - the `voltageRegulatorOn_postComp` column was replaced by 2 new columns: `regulationMode_postComp` and `regulating_postComp`

**Moved classes**
`VoltageRegulationUtils` was moved from `com.powsybl.iidm.modification.util` to `com.powsybl.iidm.network.util`.

<details>
<summary>Breaking changes on TapChanger</summary>

The following methods have been removed from the TapChanger interface and moved to the PhaseTapChanger interface and moved with the deprecated tag to the RatioTapChanger interface:
- setRegulating(boolean)
- getRegulationTerminal()
- setRegulationTerminal(Terminal)

See the deprecated methods section for more details.

</details>

<details>
<summary>Breaking changes on Voltage Regulation extension (Battery)</summary>

The extension `com.powsybl.iidm.network.extensions.VoltageRegulation` was removed and replaced by the voltageRegulation object

Users should switch to the new VoltageRegulation API:

| Removed method from VoltageRegulation extension | New method                                                                                                                           |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `isVoltageRegulatorOn()`                        | `Battery.isRegulating()`                                                                                                                     |
| `setVoltageRegulatorOn(boolean)`                | `VoltageRegulation.setRegulating(boolean)`                                                                                           |
| `getTargetV()`                                  | `Battery.getRegulatingTargetV()`                                                                                                             |
| `setTargetV(double)`                            | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`Battery.setLocalTargetV(double)` |
| `getRegulatingTerminal()`                       | `Battery.getRegulatingTerminal()`                                                                                                            |
| `setRegulatingTerminal(Terminal)`               | `VoltageRegulation.setTerminal(Terminal, double)`                                                                                    |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
battery.setTargetQ(10);
battery.getExtension(VoltageRegulation.class)
    .setVoltageRegulatorOn(true)
    .setTargetV(50);
```
Now

```java
battery.setLocalTargetQ(10)
    .setLocalTargetV(50)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .build();
```
<h4>Remote voltage regulation</h4>
Before

```java
battery.setTargetQ(10);
battery.newExtension(VoltageRegulationAdder.class)
    .withVoltageRegulatorOn(true)
    .withTargetV(50)
    .withRegulatingTerminal(remoteTerminal)
    .add();
```
Now

```java
battery.setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTargetValue(50)
        .withTerminal(remoteTerminal)
        .add();
```

</details>

| Removed method from VoltageRegulationAdder extension | New method                                                            |
|------------------------------------------------------|-----------------------------------------------------------------------|
| `withVoltageRegulatorOn(boolean)`                    | `newVoltageRegulation().withRegulating(boolean).withMode(Regulation)` |
| `withTargetV(double)`                                | `newVoltageRegulation().withTargetValue(double)`                      |
| `withRegulatingTerminal(Terminal)`                   | `newVoltageRegulation().withTerminal(Terminal)`                       |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
battery.setTargetQ(10);
battery.newExtension(VoltageRegulationAdder.class)
    .withVoltageRegulatorOn(true)
    .withTargetV(50)
    .add();
```
Now

```java
battery.setLocalTargetQ(10)
    .setLocalTargetV(50)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .add();
```
<h4>Remote voltage regulation</h4>
Before

```java
battery.setTargetQ(10);
battery.newExtension(VoltageRegulationAdder.class)
    .withVoltageRegulatorOn(true)
    .withTargetV(50)
    .withRegulatingTerminal(remoteTerminal)
    .add();
```
Now

```java
battery.setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTargetValue(50)
        .withTerminal(remoteTerminal)
        .add();
```
</details>

</details>

<details>
<summary>Deprecated methods</summary>

## Refactoring of the voltage regulation
### Battery API deprecated methods

Users should switch to the new API:

| Deprecated method    | New method                |
|----------------------|---------------------------|
| `getTargetQ()`       | `getRegulatingTargetQ()`  |
| `setTargetQ(double)` | `setLocalTargetQ(double)` |


### BatteryAdder API deprecated methods

Users should switch to the new API:

| Deprecated method    | New method                |
|----------------------|---------------------------|
| `setTargetQ(double)` | `setLocalTargetQ(double)` |

### Generator API deprecated methods

Users should switch to the new API:

| Deprecated method                 | New method                                                                                                                            |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `isVoltageRegulatorOn()`          | `VoltageRegulation.isRegulating()`                                                                                                    |
| `setVoltageRegulatorOn(boolean)`  | `VoltageRegulation.setRegulating(double)`                                                                                             |
| `setRegulatingTerminal(Terminal)` | `VoltageRegulation.setTerminal(Terminal, double)`                                                                                     |
| `getTargetV()`                    | `getRegulatingTargetV()`                                                                                                              |
| `setTargetV(double)`              | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/> else<br/>`setLocalTargetV(double)` |
| `setTargetV(double, double)`      | `VoltageRegulation.setTargetValue(double)` for the first argument<br/>`setLocalTargetV(double)` for the second one                    |
| `getEquivalentLocalTargetV()`     | `getLocalTargetV()`                                                                                                                   |
| `getTargetQ()`                    | `getRegulatingTargetQ()`                                                                                                              |
| `setTargetQ(double)`              | `setLocalTargetQ(double)`                                                                                                             |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
generator.setTargetV(20)
    .setVoltageRegulatorOn(true);
```
Now

```java
generator.setLocalTargetV(20)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .build();
```
<h4>Remote voltage regulation</h4>
Before

```java
generator.setTargetV(100, 20)
    .setRegulatingTerminal(remoteTerminal)
    .setVoltageRegulatorOn(true);
```
Now

```java
generator.setLocalTargetV(20)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTargetValue(100)
        .withTerminal(remoteTerminal)
        .build();
```
</details>

### GeneratorAdder API deprecated methods

Users should switch to the new API:

| Deprecated method                 | New method                                                                                                                          |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `setVoltageRegulatorOn(boolean)`  | `newVoltageRegulation().withRegulating(double)`                                                                                     |
| `setRegulatingTerminal(Terminal)` | `newVoltageRegulation().withTerminal(Terminal)`                                                                                     |
| `setTargetV(double)`              | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `setTargetV(double, double)`      | `newVoltageRegulation().withTargetValue(double)` for the first argument<br/>`setLocalTargetV(double)` for the second one            |
| `setTargetQ(double)`              | `setLocalTargetQ(double)`                                                                                                           |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
voltageLevel.newGenerator()
    .setTargetV(20)
    .setVoltageRegulatorOn(true);
```
Now

```java
voltageLevel.newGenerator()
    .setLocalTargetV(20)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .add();
```
<h4>Remote voltage regulation</h4>
Before

```java
voltageLevel.newGenerator()
    .setTargetV(100, 20)
    .setRegulatingTerminal(remoteTerminal)
    .setVoltageRegulatorOn(true);
```
Now

```java
voltageLevel.newGenerator()
    .setLocalTargetV(20)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTargetValue(100)
        .withTerminal(remoteTerminal)
        .add();
```
</details>

### RatioTapChanger API deprecated methods

Users should switch to the new API:

| Deprecated method                   | New method                                                     |
|-------------------------------------|----------------------------------------------------------------|
| `getRegulationMode()`               | `VoltageRegulation.getMode()`                                  |
| `setRegulationMode(RegulationMode)` | `VoltageRegulation.setMode(RegulationMode)`                    |
| `getRegulationValue()`              | `VoltageRegulation.getTargetValue()`                           |
| `setRegulationValue(double)`        | `VoltageRegulation.setTargetValue(double)`                     |
| `getTargetV()`                      | `getRegulatingTargetV()`                                       |
| `setTargetV(double)`                | `VoltageRegulation.setTargetValue(double)`                     |
| `getTargetDeadband()`               | `VoltageRegulation.getTargetDeadband()`                        |
| `setTargetDeadband(double)`         | `VoltageRegulation.setTargetDeadband(double)`                  |
| `setRegulating(double)`             | `VoltageRegulation.setRegulating(boolean)`                     |
| `getRegulationTerminal()`           | `VoltageRegulation.getTerminal()` or `getRegulatingTerminal()` |
| `setRegulationTerminal(Terminal)`   | `VoltageRegulation.setRegulationTerminal(Terminal, double)`    |

<details>
<summary>Examples</summary>
<h4>Voltage regulation</h4>
Before

```java
ratioTapChanger.setTargetV(20)
    .setRegulating(true)
    .setRegulationTerminal(regulationTerminal);
    .setTargetDeadband(0.1)
```
Now

```java
ratioTapChanger.newVoltageRegulation()
    .withMode(RegulationMode.VOLTAGE)
    .withTargetValue(20)
    .withRegulating(true)
    .withTerminal(regulationTerminal)
    .withTargetDeadband(0.1)
    .build();
```

<h4>Reactive power regulation</h4>

Before

```java
ratioTapChanger.setRegulationMode(RegulationMode.REACTIVE_POWER)
    .setRegulating(true)
    .setRegulationValue(20)
    .setRegulationTerminal(regulationTerminal)
    .setTargetDeadband(0.1);
```
Now

```java
ratioTapChanger.newVoltageRegulation()
    .withRegulating(true)
    .withMode(RegulationMode.REACTIVE_POWER)
    .withTargetValue(20)
    .withTerminal(regulationTerminal)
    .withTargetDeadband(0.1)
    .build();
```
</details>

### RatioTapChangerAdder API deprecated methods

Users should switch to the new API:

| Deprecated method                   | New method                                                                                                         |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `setRegulationMode(RegulationMode)` | `newVoltageRegulation().withMode(RegulationMode)`                                                                  |
| `setRegulationValue(double)`        | `newVoltageRegulation().withTargetValue(double)`                                                                   |
| `setTargetV(double)`                | `newVoltageRegulation().withTargetValue(double)`<br/>and `newVoltageRegulation().withMode(RegulationMode.VOLTAGE)` |
| `setRegulating(boolean)`            | `newVoltageRegulation().withRegulating(boolean)`                                                                   |
| `setRegulationTerminal(Terminal)`   | `newVoltageRegulation().withTerminal(Terminal)`                                                                    |
| `setTargetDeadband(double)`         | `newVoltageRegulation().withTargetDeadband(double)`                                                                |

<details>
<summary>Examples</summary>
<h4>Voltage regulation</h4>
Before

```java
leg.newRatioTapChanger()
    .setTargetV(20)
    .setRegulating(true)
    .setRegulationTerminal(regulationTerminal);
    .setTargetDeadband(0.1);
```
Now

```java
leg.newRatioTapChanger()
    .newVoltageRegulation()
    .withMode(RegulationMode.VOLTAGE)
    .withTargetValue(20)
    .withRegulating(true)
    .withTerminal(regulationTerminal)
    .withTargetDeadband(0.1)
    .build();
```

<h4>Reactive power regulation</h4>

Before

```java
ratioTapChanger.setRegulationMode(RegulationMode.REACTIVE_POWER)
    .setRegulating(true)
    .setRegulationValue(20)
    .setRegulationTerminal(regulationTerminal)
    .setTargetDeadband(0.1);
```
Now

```java
ratioTapChanger.newVoltageRegulation()
    .withRegulating(true)
    .withMode(RegulationMode.REACTIVE_POWER)
    .withTargetValue(20)
    .withTerminal(regulationTerminal)
    .withTargetDeadband(0.1)
    .build();
```
</details>

### ShuntCompensator API deprecated methods

Users should switch to the new API:

| Deprecated method                 | New method                                                                                                                           |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `setRegulatingTerminal(Terminal)` | `VoltageRegulation.setTerminal(Terminal, double)`                                                                                    |
| `isVoltageRegulatorOn()`          | `isRegulating()`                                                                                                                     |
| `setVoltageRegulatorOn(boolean)`  | `VoltageRegulation.setRegulating(boolean)`                                                                                           |
| `getTargetV()`                    | `getRegulatingTargetV()`                                                                                                             |
| `setTargetV(double)`              | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `getTargetDeadband()`             | `VoltageRegulation.getTargetDeadband()`                                                                                              |
| `setTargetDeadband(double)`       | `VoltageRegulation.setTargetDeadband(double)`                                                                                        |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
shuntCompensator.setTargetV(20)
    .setVoltageRegulatorOn(true)
    .setTargetDeadband(0.1);
```
Now

```java
shuntCompensator.setLocalTargetV(20)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTargetDeadband(0.1)
        .build();
```

<h4>Remote voltage regulation</h4>

Before

```java
shuntCompensator.setTargetV(20)
    .setVoltageRegulatorOn(true)
    .setRegulationTerminal(regulationTerminal)
    .setTargetDeadband(0.1);
```
Now

```java
shuntCompensator.newVoltageRegulation()
    .withRegulating(true)
    .withMode(RegulationMode.VOLTAGE)
    .withTargetValue(20)
    .withTerminal(regulationTerminal)
    .withTargetDeadband(0.1)
    .build();
```
</details>

### ShuntCompensatorAdder API deprecated methods

Users should switch to the new API:

| Deprecated method                 | New method                                                                                                                          |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `setRegulatingTerminal(Terminal)` | `newVoltageRegulation().withTerminal(Terminal)`                                                                                     |
| `setVoltageRegulatorOn(double)`   | `newVoltageRegulation().withRegulating(double)`                                                                                     |
| `setTargetV(double)`              | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `setTargetDeadband(double)`       | `newVoltageRegulation().withTargetDeadband(double)`                                                                                 |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
voltageLevel.newShuntCompenator()
    .setTargetV(20)
    .setVoltageRegulatorOn(true)
    .setTargetDeadband(0.1);
```
Now

```java
voltageLevel.newShuntCompenator()
    .setLocalTargetV(20)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .withTargetDeadband(0.1)
        .add();
```

<h4>Remote voltage regulation</h4>

Before

```java
voltageLevel.newShuntCompenator()
    .setTargetV(20)
    .setVoltageRegulatorOn(true)
    .setRegulationTerminal(regulationTerminal)
    .setTargetDeadband(0.1);
```
Now

```java
voltageLevel.newShuntCompenator()
    .newVoltageRegulation()
        .withRegulating(true)
        .withMode(RegulationMode.VOLTAGE)
        .withTargetValue(20)
        .withTerminal(regulationTerminal)
        .withTargetDeadband(0.1)
        .add();
```
</details>

### StaticVarCompensator API deprecated methods

Users should switch to the new API:

| Deprecated method                   | New method                                                                                                                           |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `getVoltageSetpoint()`              | `getRegulatingTargetV()`                                                                                                             |
| `setVoltageSetpoint(double)`        | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `getReactivePowerSetpoint()`        | `getRegulatingTargetQ()`                                                                                                             |
| `setReactivePowerSetpoint(double)`  | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetQ(double)` |
| `getRegulationMode()`               | `VoltageRegulation.getMode()`                                                                                                        |
| `setRegulationMode(RegulationMode)` | `VoltageRegulation.setMode(RegulationMode)`                                                                                          |
| `setRegulating(boolean)`            | `VoltageRegulation.setRegulating(boolean)`                                                                                           |
| `setRegulatingTerminal(Terminal)`   | `VoltageRegulation.setTerminal(Terminal, double)`                                                                                    |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
staticVarCompensator.setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setRegulationMode(RegulationMode.VOLTAGE)
    .setRegulating(true);
```
Now

```java
staticVarCompensator.setLocalTargetV(20)
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .build();
```

<h4>Remote voltage regulation</h4>

Before

```java
staticVarCompensator.setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setVoltageRegulatorOn(true)
    .setRegulatingTerminal(regulationTerminal);
```
Now

```java
staticVarCompensator.setLocalTargetQ(10)
    .newVoltageRegulation()
        .withRegulating(true)
        .withMode(RegulationMode.VOLTAGE)
        .withTargetValue(20)
        .withTerminal(regulationTerminal)
        .build();
```
</details>

### StaticVarCompensatorAdder API deprecated methods

Users should switch to the new API:

| Deprecated method                   | New method                                                                                                                          |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `setVoltageSetpoint(double)`        | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `setReactivePowerSetpoint(double)`  | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetQ(double)` |
| `setRegulationMode(RegulationMode)` | `newVoltageRegulation().withMode(ReguationMode)`                                                                                    |
| `setRegulating(boolean)`            | `newVoltageRegulation().withRegulating(boolean)`                                                                                    |
| `setRegulatingTerminal(Terminal)`   | `newVoltageRegulation().withTerminal(Terminal)`                                                                                     |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
voltageLevel.newStaticVarCompensator()
    .setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setRegulationMode(RegulationMode.VOLTAGE)
    .setRegulating(true);
```
Now

```java
voltageLevel.newStaticVarCompensator()
    .setLocalTargetV(20)
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .build();
```

<h4>Remote voltage regulation</h4>

Before

```java
voltageLevel.newStaticVarCompensator()
    .setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setRegulating(true)
    .setRegulatingTerminal(regulationTerminal);
```
Now

```java
voltageLevel.newStaticVarCompensator()
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withRegulating(true)
        .withMode(RegulationMode.VOLTAGE)
        .withTargetValue(20)
        .withTerminal(regulationTerminal)
        .build();
```
</details>

### VoltageSourceConverter API deprecated methods

Users should switch to the new API:

| Deprecated method                  | New method                                                                                                                           |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `isVoltageRegulatorOn()`           | `isRegulating(MSA)`                                                                                                                  |
| `setVoltageRegulatorOn(boolean)`   | `VoltageRegulation.setRegulating(boolean)`                                                                                           |
| `getVoltageSetpoint()`             | `getRegulatingTargetV()`                                                                                                             |
| `setVoltageSetpoint(double)`       | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `getReactivePowerSetpoint()`       | `getRegulatingTargetQ()`                                                                                                             |
| `setReactivePowerSetpoint(double)` | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetQ(double)` |

### VoltageSourceConverterAdder API deprecated methods

Users should switch to the new API:

| Deprecated method                  | New method                                                                                                                          |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `setVoltageRegulatorOn(boolean)`   | `newVoltageRegulation().withRegulating(boolean)`                                                                                    |
| `setVoltageSetpoint(double)`       | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `setReactivePowerSetpoint(double)` | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetQ(double)` |

### VscConverterStation API deprecated methods

Users should switch to the new API:

| Deprecated method                  | New method                                                                                                                           |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `isVoltageRegulatorOn()`           | `isRegulating()`                                                                                                                     |
| `setVoltageRegulatorOn(boolean)`   | `VoltageRegulation.setRegulating(boolean)`                                                                                           |
| `getVoltageSetpoint()`             | `getRegulatingTargetV()`                                                                                                             |
| `setVoltageSetpoint(double)`       | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `getReactivePowerSetpoint()`       | `getRegulatingTargetQ()`                                                                                                             |
| `setReactivePowerSetpoint(double)` | If the `VoltageRegulation.Terminal` is present<br/>`VoltageRegulation.setTargetValue(double)`<br/>else<br/>`setLocalTargetQ(double)` |
| `setRegulatingTerminal(Terminal)`  | `VoltageRegulation.setTerminal(Terminal, double)`                                                                                    |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
vscConverterStation.setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setRegulationMode(RegulationMode.VOLTAGE)
    .setVoltageRegulatorOn(true);
```
Now

```java
vscConverterStation.setLocalTargetV(20)
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .build();
```

<h4>Remote voltage regulation</h4>

Before

```java
vscConverterStation.setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setVoltageRegulatorOn(true)
    .setRegulatingTerminal(regulationTerminal);
```
Now

```java
vscConverterStation.setLocalTargetQ(10)
    .newVoltageRegulation()
        .withRegulating(true)
        .withMode(RegulationMode.VOLTAGE)
        .withTargetValue(20)
        .withTerminal(regulationTerminal)
        .build();
```
</details>

### VscConverterStationAdder API deprecated methods

Users should switch to the new API:

| Deprecated method                  | New method                                                                                                                          |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `setVoltageRegulatorOn(boolean)`   | `newVoltageRegulation().withRegulating(boolean)`                                                                                    |
| `setVoltageSetpoint(double)`       | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetV(double)` |
| `setReactivePowerSetpoint(double)` | If VoltagRegulation.Terminal is present<br/>`newVoltageRegulation().withTargetValue(double)`<br/>else<br/>`setLocalTargetQ(double)` |
| `setRegulatingTerminal(Terminal)`  | `newVoltageRegulation().withTerminal(Terminal)`                                                                                     |

<details>
<summary>Examples</summary>
<h4>Local voltage regulation</h4>
Before

```java
voltageLevel.newVscConverterStation()
    .setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setVoltageRegulatorOn(true);
```
Now

```java
voltageLevel.newVscConverterStation()
    .setLocalTargetV(20)
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withMode(RegulationMode.VOLTAGE)
        .withRegulating(true)
        .build();
```

<h4>Remote voltage regulation</h4>

Before

```java
voltageLevel.newVscConverterStation()
    .setVoltageSetpoint(20)
    .setReactivePowerSetpoint(10)
    .setVoltageRegulatorOn(true)
    .setRegulatingTerminal(regulationTerminal);
```
Now

```java
voltageLevel.newVscConverterStation()
    .setLocalTargetQ(10)
    .newVoltageRegulation()
        .withRegulating(true)
        .withMode(RegulationMode.VOLTAGE)
        .withTargetValue(20)
        .withTerminal(regulationTerminal)
        .build();
```
</details>

### EurostagTutorialExample1Factory API deprecated methods

Users should switch to the new API:

| Deprecated method                                | New method                                                                                         |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `createWithRemoteReactiveAndVoltageGenerators()` | the new voltage regulation object can't define a Reactive and Voltage regulation, only one allowed |
| `createWithLocalReactiveAndVoltageGenerator()`   | the new voltage regulation object can't define a Reactive and Voltage regulation, only one allowed |

### GeneratorModification API deprecated methods

Users should switch to the new API:

| Deprecated method                | New method                                   |
|----------------------------------|----------------------------------------------|
| `getVoltageRegulatorOn()`        | `VoltageRegulation.isRegulating()`           |
| `setVoltageRegulatorOn(boolean)` | `VoltageRegulation.setIsRegulating(boolean)` |

### GeneratorModificationSpec deprecated methods

Users should switch to the new API:

| Deprecated attributes        | New attribute                                                   |
|------------------------------|-----------------------------------------------------------------|
| `Boolean voltageRegulatorOn` | `RegulationMode voltageRegulationMode` and `Boolean regulating` |


</details>
