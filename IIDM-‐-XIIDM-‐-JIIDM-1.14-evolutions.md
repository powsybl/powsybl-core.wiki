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


