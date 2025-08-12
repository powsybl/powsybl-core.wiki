# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM

## CGMES
### OperationalLimitSet name and rdfid storage in IIDM
CGMES OperationalLimitSet name and rdf:id shouldn't be looked for on IIDM Line, TwoWindingsTransformer, ThreeWindingsTransformer's Leg and DanglingLine anymore, in the `"CGMES.OperationalLimitSet_identifiers"` property.
Instead, these values are now stored directly on IIDM OperationalLimitsGroup in new properties named `"CGMES.OperationalLimitSetName"` and `"CGMES.OperationalLimitSetRdfID"`.

Note that the old property is no more used (not generated nor read).


## PSS/E
### Improve substations support with areas

The `ContainersMapping#create(...)` method has an additional parameter: an integer function to assign an area to the bus of a given number:
`ToIntFunction<Integer> busToControlArea`

<br/>




# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers




<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods
