# PlatformConfig changes
- `PlatformConfig::moduleExists` and `PlatformConfig::getModuleConfig` have been deprecated, the `PlatformConfig::getOptionalModuleConfig` should be used instead.
- Similary `ModuleConfigRepository::moduleExists` has been deprecated, please refer to the `Optional` returned by `ModuleConfigRepository::getModuleConfig`.
- `PlatformConfig::getConfigDir` now returns an `Optional<Path>` instead of a `Path`.

# IIDM identifiers for CGMES imports: CGMES mRID or CGMES rdf:ID
Starting from 4.9.0 release, IIDM identifiers are equal to CGMES mRIDs (Master Resource Identifiers). 
Nonetheless, the 4.9.1 release introduced a configuration parameter for CGMES Import, which allows the source for IIDM identifiers to be set to **rdf:ID** (Resource Description Framework Identifiers). RDF identifiers are built from CGMES mRIDs prefixed with a `_` character.

The name of the new parameter is `iidm.import.cgmes.source-for-iidm-id`. Its possible values are: `mRID`, `rdfID`. Case is not relevant in the parameter value.

Below is an example to set IIDM identifiers to rdf:ID:

```java
Properties importParams = new Properties();
importParams.put(CgmesImport.SOURCE_FOR_IIDM_ID, CgmesImport.SOURCE_FOR_IIDM_ID_RDFID);
Network network = Importers.loadNetwork(Path.of("pathToFile"), LocalComputationManager.getDefault(), ImportConfig.load(), importParams);
```

# CGMES Utils

`CgmesExportUtil.getTerminalSide(Terminal, Connectable)` has been deprecated. Use `getTerminalSequenceNumber(Terminal)` instead.

# Move GL CGMES conversion into core

The CGMES import post-processor allowing GL conversion has been moved into core repository. Your dependency might require to be changed in order to work.

# Possible values for import/export parameters

For some importers' and exporters' parameters, the scope of possible values has been defined. For example, in CGMES exporter, the parameter `iidm.export.cgmes.profiles` can only contain `EQ`, `TP`, `SSH` and `SV` values. Any other value will throw an exception.

These restrictions have been listed below:

| importer/exporter | name | possible values |
| ------- | ------ | ------- |
| CGMES exporter | `iidm.export.cgmes.profiles` | `EQ TP SSH SV` |
| XML exporter | `iidm.export.xml.extensions` | All extensions available in path |
| XML importer | `iidm.import.xml.extensions` | All extensions available in path |

# Deleted `ConversionParameters`

The final class `ConversionParameters` has been deleted. Use `Parameter` and its new static methods instead.

# Throw exception when trying to access component of removed equipment 

Trying to access a component (parent, terminal, etc) of a removed equipment used to return `null`. It now throws an exception.


