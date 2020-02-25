## Migrate to IIDM/XIIDM 1.1

At this release, IIDM has been changed to version 1.1. Consequently, if you are using a XIIDM converter from powsybl-core v3.2.0 and above to write IIDM network files **in version 1.1**, you should use a XIIDM converter from powsybl-core v3.2.0  to read them as well without issues.

**Please note that it is possible to read and write XIIDM files in previous IIDM-XML versions.**

In order to **write** XIIDM files in previous versions (e.g. the version 1.0), you need to use the following configuration property:
```yaml
import-export-parameters-default-value:
  iidm.export.xml.version: "1.0"
```
or use the Java object `ExportOptions` in your parameters with a suitable set version:
```java
... // do something
ExportOptions options = new ExportOptions().setVersion("1.0");
NetworkXml.write(network, options, path);
... // do something
```

:warning: *Writing XIIDM files in previous versions will only be possible if the network you want to serialize has no new features or has only new features that can be interpreted in the previous versions.*

Reading XIIDM files in previous versions does not require any particular configuration.

The new features of IIDM/XIIDM 1.1 are:

### Regulating terminal for `StaticVarCompensator`
`StaticVarCompensator` can now regulate remotely. Hence, a new field `regulatingTerminal` is added if it is the case when serialized in a XIIDM file. This feature can not be interpreted by version 1.0: if your network has a static var compensator with a remote regulating terminal, the serialization in version 1.0 will fail. You will have to serialize it in version 1.1.

### `ThreeWindingsTransformer`
`ThreeWindingsTransformer` can now support a ratio tap changer and a phase tap changer at each of its legs. Furthermore, each leg has a magnetizing conductance (`g1`, `g2` or `g3`) and a magnetizing susceptance (`b1`, `b2` or `b3`). It also now has a `ratedU0` attribute which indicates the theorical nominal voltage of its bus star. By default, `ratedU0` equals to `ratedU1` (nominal voltage at leg 1). 

These features can not always be interpreted by version 1.0: if your network has a three windings transformer with `g2`, `b2`, `g3` or `b3` which does not equal to zero, `ratedU0` which does not equal  `ratedU1`, a phase tap changer on any leg or a ratio tap changer on leg 1, the serialization in version 1.0 will fail. You will have to serialize it in version 1.1.

### Regulation for `ShuntCompensator`

Shunt compensators can now be regulated. New attributes (`regulation (boolean)`, `targetV (double)`, `targetDeadband (double)` and `regulatingTerminal (Terminal)`) have been added to `ShuntCompensator` and can be set and accessed. However, to serialize or deserialize a shunt compensator with any of these attributes with a non-default value, IIDM-XML version 1.1 must be used. Otherwise, the serialization and deserialization will fail.

To know more about these attributes and their default values, [go to the documentation page of `ShuntCompensator`](http://www.powsybl.org/docs/iidm/model/shuntCompensator.html).

### `targetDeadband` attribute in `RatioTapChanger` and `PhaseTapChanger`

The attribute `targetDeadband` in `RatioTapChanger` and `PhaseTapChanger` is now required **if** `RatioTapChanger.regulating` is set to `true` or `PhaseTapChanger.regulationMode` is not set to `FIXED_TAP`.

If `targetDeadband` is not defined in these cases, an exception will be thrown. Hence, add the line:
```java
tapChangerAdder.setTargetDeadband(0.0);
```
to keep the same behavior as before. Of course, you can also add another value if it is more appropriate to your use case. At any rate, in the cases described above, `targetDeadband` should not be `Double.NaN`.

### Network extensions' versions are configurable when exporting

From this release, the network extensions' XML serializers are versionable. By default, network extensions will be exported in the most recent version supported by their XML serializer **and** compatible with the IIDM-XML version in which the network will be exported.
If you want to export the extension in a specific previous version (X.Y.Z) supported by their XML serializer **and** compatible with the IIDM-XML version in which the network will be exported, you will have to update your configuration:

```yaml
import-export-parameters-default-value:
  iidm.export.xml.extensionName.version: "X.Y.Z"
```

## Deprecate `AbstractConnectableXml.writeCurrentLimits` methods without an `IidmXmlVersion` parameter

From this release, the methods `AbstractConnectableXml.writeCurrentLimits(Integer, CurrentLimits, XMLStreamWriter)` and `AbstractConnectableXml.writeCurrentLimits(Integer, CurrentLimits, XMLStreamWriter, String)` are deprecated. In order to keep the same behavior, instead of:
```java
AbstractConnectableXml.writeCurrentLimits(index, limits, writer);
AbstractConnectableXml.writeCurrentLimits(index, limits, writer, nsUri);
```
respectively use:
```java
AbstractConnectableXml.writeCurrentLimits(index, limits, writer, IidmXmlConstants.CURRENT_IIDM_XML_VERSION);
AbstractConnectableXml.writeCurrentLimits(index, limits, writer, nsUri, IidmXmlConstants.CURRENT_IIDM_XML_VERSION);
```

## Default IIDM implementation depends on configuration

From this release, the default IIDM implementation is not hard-coded anymore, it can be found in the dependencies graph or in the configuration. Hence, it is now necessary to add an implementation of PowSyBl configuration in your `pom.xml` file whenever an IIDM implementation is called. In order to keep the behavior of previous releases, if the default IIDM implementation is called in your test, add this dependency:
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-config-test</artifactId>
  <version>3.2.0</version>
  <scope>test</scope>
</dependency>
```
and if it is called elsewhere, add:
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-config-classic</artifactId>
  <version>3.2.0</version>
</dependency>
```
To know more about this new configuration module, go to the documentation page of [network module configuration](http://www.powsybl.org/docs/configuration/modules/network.html).

## Change property name in load-flow configuration module

From this release, the name of the property to choose the load-flow default implementation is not `default` anymore but `default-impl-name`. Replace your configuration accordingly as follows:
```yaml
load-flow:
    default-impl-name: your-default-implementation-name
```
instead of:
```yaml
load-flow:
    default: your-default-implementation-name
```

## Moved classes from iidm-impl artifact to iidm-api artifact
The following classes have moved

Before:
```
com.powsybl.iidm.network.impl.Validable
com.powsybl.iidm.network.impl.ValidationException
com.powsybl.iidm.network.impl.ValidationUtil
```

After:
```
com.powsybl.iidm.network.Validable
com.powsybl.iidm.network.ValidationException
com.powsybl.iidm.network.ValidationUtil   
```

## IEEE CDF import format has been renamed
`IEEE CDF` is now `IEEE-CDF`. Be careful to update your code accordingly e.g. replace:
```java
Importer ieeeCdfImporter = Importers.getImporter("IEEE CDF");
```
by
```java
Importer ieeeCdfImporter = Importers.getImporter("IEEE-CDF");
```

## `InternalConnectionAdder` does not inherit from `IdentifiableAdder` anymore

From this release, `InternalConnectionAdder` does not inherit from `IdentifiableAdder` anymore. Therefore, the methods `InternalConnectionAdder.setId(String)`, `InternalConnectionAdder.setName(String)` and `InternalConnectionAdder.setEnsureIdUnicity(boolean)` do not exist anymore. Be careful to delete them from your code.

## New Extension API
A new extension API is available. It allows to choose the extension implementation at runtime. It works like this:
```java
// Old API
// new Extension hardcodes the implementation
extendable.addExtension(Extension.class, new Extension(data));

// new API
// the extension implementation is selected at 
// runtime based on the implementation of the extendable.
// This is only possible for extensions that
// have been migrated to the new API.
extendable.newExtension(ExtensionBuilder.class).withData(data).add();
```
Using the previous API still works, but extensions will be gradually migrated to the new API. Using extensions that have been migrated to the new API with the old API will not be compatible: you will usually need to replace `new Extension()` by `new ExtensionImpl()`
For clients, migrating to the new API means that their code will be usable by other implementations than the default in memory implementation.

### Loadflow validation. `StaticVarCompensator` check.

`StaticVarCompensator` check has been extended to support remote control. 
A new argument `Vcontrolled` has been added to method `checkSVCs`. Now, this method has three voltage arguments: <br>
`vControlled` specifies the voltage of the controlled bus. <br>
`vController` specifies the  voltage of the controller bus and <br>
`nominalVcontroller` specifies the nominal voltage of the controller bus.<br>

`vControlled` and `vController` must be equal if the control is local (controlled and controller buses are the same) and will have different values when the control is remote.
