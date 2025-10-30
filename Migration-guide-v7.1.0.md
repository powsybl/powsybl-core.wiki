# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## CGMES
### Renaming CGMES shortcircuit package
Package `com.powsybl.cgmes.shorcircuit` was renamed into `com.powsybl.cgmes.shortcircuit`. (Fixes "shor**t**" )


<br/>





# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers
## AC/DC Converters without a PCC Terminal

Custom IIDM implementations should adapt to the updated AC/DC Converters validation rules tested in IIDM TCK:
- `com.powsybl.iidm.network.tck.AbstractAcDcConverterTest#testCreationError`
- `com.powsybl.iidm.network.tck.AbstractAcDcConverterTest#testTwoAcTerminals`



<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

