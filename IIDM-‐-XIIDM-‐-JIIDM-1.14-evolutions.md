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