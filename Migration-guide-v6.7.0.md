# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## New UCTE naming strategy

If you have a custom UCTE naming strategy (i.e. a class implementing `com.powsybl.ucte.converter.NamingStrategy`), you should implement the following method:
- `void initializeNetwork(Network network);`

<br/>
By default, the "Default" naming strategy is used when exporting a network in UCTE.
If you want to use the new naming strategy, you should define the following property in your configuration:
- `ucte.export.naming-strategy`: `Counter`


<br/>

## Replacing `CGMES.switchType` property
Any access to the `CGMES.switchType` property should be replaced with `CGMES.originalClass` property. For instance:
```java
String cgmesSwitchType = network.getSwitch("someSwitchUUID").getProperty("CGMES.switchType");
```
should be replaced by:
```java
String cgmesSwitchType = network.getSwitch("someSwitchUUID").getProperty(Conversion.PROPERTY_CGMES_ORIGINAL_CLASS);
```

Similarly, any network saved to a serialized IIDM file should be updated by replacing all occurences of `CGMES.switchType` with `CGMES.originalClass` property, in case the network needs to be exported to CGMES and the original CGMES switch types are needed.
You could do this with following code:
```java
for (Switch s : network.getSwitches()) {
    String cgmesSwitchType = s.getProperty("CGMES.switchType");
    if (cgmesSwitchType != null) {
        s.setProperty("CGMES.originalClass", cgmesSwitchType);
    }
}
```


# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers

## Initialize an adder with an existing object
Custom IIDM implementation maintainers should add the following method in their Network implementations:
- `LineAdder newLine(Line line)`.



<br/>


# ![Test Data Change](https://img.shields.io/badge/-Test%20Data%20Change-c98e00.svg) Changes in the test data 

