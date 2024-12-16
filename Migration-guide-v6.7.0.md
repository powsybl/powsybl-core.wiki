# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## New UCTE naming strategy

If you have a custom UCTE naming strategy (i.e. a class implementing `com.powsybl.ucte.converter.NamingStrategy`), you should implement the following method:
- `void initializeNetwork(Network network);`

<br/>
By default, the "Default" naming strategy is used when exporting a network in UCTE.
If you want to use the new naming strategy, you should define the following property in your configuration:
- `ucte.export.naming-strategy`: `Counter`


<br/>


# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers


<br/>


# ![Test Data Change](https://img.shields.io/badge/-Test%20Data%20Change-c98e00.svg) Changes in the test data 

