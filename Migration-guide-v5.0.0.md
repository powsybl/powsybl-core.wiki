# Breaking changes

## Remove dangling switches when removing connectable
Starting from this release `Connectable::remove(boolean removeDanglingSwitches)` has been removed and is replaced by a `NetworkModification` called `RemoveFeederBay`. Hence, replace
```java
connectable.remove(true);
```
with
```java
new RemoveFeederBay(connectable.getId()).apply(network);
```

## CGMES functional logs
In this release, a few functional logs have been added to CGMES import. To that end, the `CgmesModel::read` methods all have a `Reporter` as an additional argument. Either call `read` with an implementation of `Reporter` API or use dummy implementation `Reporter.NO_OP` if you do not want any reports.

## Connect voltage level on line
Starting from this release
- the deprecated `ConnectVoltageLevelOnLine` constructors have been removed, and the remaining constructor is now package private; please use `ConnectVoltageLevelOnLineBuilder` instead
- `ConnectVoltageLevelOnLineBuilder::withPercent` has been replaced by `ConnectVoltageLevelOnLineBuilder::withPositionPercent`
- `ConnectVoltageLevelOnLineBuilder::withVoltageLevelId` has been removed as it is redundant

## Create line on line
Starting from this release
- the deprecated `CreateLineOnLine` constructors have been removed, please use `CreateLineOnLineBuilder` instead
- `CreateLineOnLineBuilder::withPercent` has been replaced by `CreateLineOnLineBuilder::withPositionPercent`
- `CreateLineOnLineBuilder::withVoltageLevelId` has been removed as it is redundant


