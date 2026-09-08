# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM
### IIDM 1.18
#### Adaptations for IIDM 1.18
Downstream projects should:

- Upgrade the version in their XIIDM / JIIDM unit test files corresponding to the current version:

  - For ".xiidm" or ".xml" files: replace `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_17"` with `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_18"`;

  - For ".json" or ".jiidm" files: replace `"version" : "1.17"` with `"version" : "1.18"`.

### Other
#### R on HVDC line
Negative R values on HVDC lines are now forbidden.


## Reduced limits
The constructors of the following classes take an additional `permanentLimitName` parameter:
- `AbstractReducedLoadingLimits`
- `ReducedActivePowerLimits`
- `ReducedApparentPowerLimits`
- `ReducedCurrentLimits`

## Math
### Matrix
If you have defined implementations of the `Matrix` interface, you must implement the following methods:
- `void print(PrintStream out, List<String> rowNames, List<String> columnNames, PrintConfig config)`
- `void print(PrintStream out, PrintConfig config)`

## Load flow validation

The following methods were renamed:

| Class | Old name | New name |
| --- | --- | --- |
| `GeneratorsValidation` | `checkGenerators(Generator, ...)` | `checkGenerator(Generator, ...)` |
| `GeneratorsValidation` | `checkGenerators(String, ...)` | `checkGenerator(String, ...)` |
| `ShuntCompensatorsValidation` | `checkShunts(ShuntCompensator, ...)` | `checkShunt(ShuntCompensator, ...)` |
| `ShuntCompensatorsValidation` | `checkShunts(String, ...)` | `checkShunt(String, ...)` |
| `StaticVarCompensatorsValidation` | `checkSVCs(StaticVarCompensator, ...)` | `checkSVC(StaticVarCompensator, ...)` |
| `StaticVarCompensatorsValidation` | `checkSVCs(String, ...)` | `checkSVC(String, ...)` |
| `BusesValidation` | `checkBuses(Bus, ...)` | `checkBus(Bus, ...)` |
| `BusesValidation` | `checkBuses(String, ...)` | `checkBus(String, ...)` |



<br/>


## Dependencies


## Other


<br>


# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers


## IIDM
### R on HVDC line checks
Custom IIDM implementations maintainers must:
- ensure that all their implementations of `HvdcLineAdder` check that there is no negative r value (either check when setting r or when creating the HvdcLine with `add()`)
- ensure that all their implementations of `HvdcLine` forbid negative r values in the `setR(...)` method.


<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods


