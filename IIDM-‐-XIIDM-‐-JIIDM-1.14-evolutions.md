# Features

## Properties on OperationalLimitsGroup

`OperationalLimitsGroup` can now have properties. They work as the properties on regular network elements, except that no notifications are emitted when properties are added, changes or removed.

**Example:**
```java
Line l = network.getLine("L");
OperationalLimitsGroup group = l.getOperationalLimitsGroup1("Group_1").orElseThrow();
String property1 = "property_1";
String property2 = "property_2";
group.setProperty(property1, "A");
assertAll(
        () -> assertTrue(group.hasProperty()),
        () -> assertTrue(group.hasProperty(property1)),
        () -> assertFalse(group.hasProperty(property2)),
        () -> assertEquals(Set.of(property1), group.getPropertyNames()),
        () -> assertEquals("A", group.getProperty(property1)),
        () -> assertNull(group.getProperty(property2)),
        () -> assertEquals("DEFAULT", group.getProperty(property2, "DEFAULT")));

assertDoesNotThrow(() -> group.removeProperty(property2));
assertEquals(Set.of(property1), group.getPropertyNames());

group.removeProperty(property1);
assertAll(
        () -> assertFalse(group.hasProperty()),
        () -> assertFalse(group.hasProperty(property1)),
        () -> assertEquals(Set.of(), group.getPropertyNames()),
        () -> assertNull(group.getProperty(property1)));
```

## Load tap changing capabilities on phase tap changers

- Both `iidm:PhaseTapChanger`-s and `iidm:RatioTapChanger`-s have a `loadTapChangingCapabilities` attribute, indicating if tap position can be changed while the transformer is carrying current.
- The `TapChanger.regulating` status can be enabled **only if** `TapChanger.loadTapChangingCapabilities` is true.
- Backward compatibility for serialized iIDM in previous (iIDM <= v1.13) versions:
  - Phase Tap Changers are all assumed to be with `loadTapChangingCapabilities` set to true.
  - Ratio Tap Changers having `loadTapChangingCapabilities` set to false and regulating set to true are imported with regulating set to false.

CGMES use case: the corresponding flag in CIM is `cim:TapChanger.ltcFlag`, which exists then for both `cim:RatioTapChanger` and `cim:PhaseTapChanger`.


## Phase tap changers' FIXED_TAP regulation mode removal
Having a phase tap changer in a `FIXED_TAP` regulation mode is similar to having a non-regulating `PhaseTapChanger`. This non-regulating status is already represented with the `regulating` boolean. Therefore this mode induces confusion in the possible combinations of the (`regulationMode`, `regulating`) attributes couples.

Starting from this version, a `PhaseTapChanger` regulation mode can only be set among the two following ones: `CURRENT_LIMITER`, `ACTIVE_POWER_CONTROL`. The mode is required in `STEADY_STATE_HYPOTHESIS` validation level, and having an empty mode is only allowed in `EQUIPMENT` validation level.

To assure the retro-compatibility on previous IIDM versions, when a phase tap changer is imported with a `FIXED_TAP` regulation mode, a warning message is logged, the regulation mode is set to the default value (`CURRENT_LIMITER`) and `regulating` is set to `false`.

## Static var compensator regulation
Starting from this version, a new `regulating` flag is available on static var compensators. It allows to switch from regulating to non-regulating without losing information about the regulation mode defined for the SVC (previously, to disable regulation, you would have to change the regulation mode to `OFF`).
As a consequence, regulation mode `OFF` is removed.

The default regulation mode value is set to `VOLTAGE` if none is given in the first place.

To assure the retro-compatibility on previous IIDM versions, when a SVC is imported with a `OFF` regulation mode, the regulation mode is set to the default value (`VOLTAGE`) and `regulating` is set to `false`.

## Solved values
Load flow runs compute the tap positions of tap changers and the section counts of compensators. But with the previous IIDM versions, the load flow models replaced the original values with the resulting values. This was a problem because running another load flow on the same network may give different results.
To avoid this, new attributes were introduced in IIDM v1.14:
- `TapChanger.getSolvedTapPosition()`
- `ShuntCompensator.getSolvedSectionCount()`

New methods were also introduced to replace the original values with the solved values.  
See [powsybl-core 6.8.0 migration guide](https://github.com/powsybl/powsybl-core/wiki/Migration-guide-v6.8.0#solved-values) for more details.


<br/>
<br/>

## Detailed DC model (beta)
**:warning: Disclamer: This feature is currently in beta version**:
- Future releases will enhance this model with support for DC topology processing and serialization/deserialization.
- These improvements will introduce breaking changes and will not be backward compatible.

Currently, this model is only available in the iIDM representation (and not in the serialization formats).

See the documentation [here](https://powsybl.readthedocs.io/projects/powsybl-core/en/stable/grid_model/network_subnetwork.html#dc-equipments) for details.

