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