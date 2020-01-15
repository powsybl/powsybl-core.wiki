## Migrate to IIDM 1.1

At this release, IIDM has been changed to version 1.1. Consequently, if you are using a XIIDM converter from powsybl-core v3.2.0 and above to write IIDM network files, you should use a XIIDM converter from powsybl-core v3.2.0  to read them as well without issues.

The new features of IIDM 1.1 are:

### Regulating terminal for `StaticVarCompensator`
`StaticVarCompensator` can now regulate remotely. Hence, a new field `regulatingTerminal` is added if it is the case when serialized in a XIIDM file.

### `ThreeWindingsTransformer`
`ThreeWindingsTransformer` can now support a ratio tap changer and a phase tap changer at each of its legs. Furthermore, each leg has a magnetizing conductance (`g1`, `g2` or `g3`) and a magnetizing susceptance (`b1`, `b2` or `b3`).
