## Migrate to IIDM/XIIDM 1.1

At this release, IIDM has been changed to version 1.1. Consequently, if you are using a XIIDM converter from powsybl-core v3.2.0 and above to write IIDM network files **in version 1.1**, you should use a XIIDM converter from powsybl-core v3.2.0  to read them as well without issues.

**Please note that it is possible to read and write XIIDM files in previous IIDM-XML versions.**

In order to **write** XIIDM files in previous versions (e.g. the version 1.0), you need to use the following configuration property:
```yaml
import-export-parameters-default-value:
  iidm.export.xml.version: 1.0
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

### Shunt Compensator

The shunt compensator' model and its serialization has been entirely changed in this new IIDM-XML version.

#### Regulation

Shunt compensators can now be regulated. New attributes (`regulation (boolean)`, `targetV (double)`, `targetDeadband (double)` and `regulatingTerminal (Terminal)`) have been added to `ShuntCompensator` and can be set and accessed. However, to serialize or deserialize a shunt compensator with any of these attributes with a non-default value, IIDM-XML version 1.1 must be used. Otherwise, the serialization and deserialization will fail.

To know more about these attributes and their default values, [go to the documentation page of `ShuntCompensator`](http://www.powsybl.org/docs/iidm/model/shuntCompensator.html).

#### Linear and Non-linear shunt compensator's models

```
TODO
```

## Deprecated `AbstractConnectableXml.writeCurrentLimits` methods

From this release, the methods `AbstractConnectableXml.writeCurrentLimits(Integer, CurrentLimits, XMLStreamWriter)` and `AbstractConnectableXml.writeCurrentLimits(Integer, CurrentLimits, XMLStreamWriter, String)` are deprecated. The IIDM-XML version (Java object `IidmXmlVersion`) has to be explicitly put as a parameter as well. To keep **the same behavior** please respectively write:
```java
AbstractConnectableXml.writeCurrentLimits(1, limits, writer, IidmXmlConstants.CURRENT_IIDM_XML_VERSION);
AbstractConnectableXml.writeCurrentLimits(1, limits, writer, nsUri, IidmXmlConstants.CURRENT_IIDM_XML_VERSION);
```
instead of:
```java
AbstractConnectableXml.writeCurrentLimits(1, limits, writer);
AbstractConnectableXml.writeCurrentLimits(1, limits, writer, nsUri);
```