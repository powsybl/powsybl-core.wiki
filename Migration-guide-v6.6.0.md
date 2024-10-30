# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## CGMES
### Line and substation containers

- `Conversion.getFictitiousVoltageLevelForNodeInContainer(String containerId, String nodeId)`
was removed.  
Instead, use `SubstationIdMapping.getFictitiousVoltageLevelForContainer(String containerId, String nodeId)`.

- `CgmesModel` has two new methods that should be implemented if you have classes implementing this interface:
  - `Optional<String> node(CgmesTerminal t, boolean nodeBreaker);`
  - `Optional<CgmesContainer> nodeContainer(String nodeId);`




<br/>

# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers

