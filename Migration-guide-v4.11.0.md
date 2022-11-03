# Breaking changes

## Remove feeder bay
Starting from this release `Connectable::remove(boolean removeDanglingSwitches)` has been removed and is replaced by a `NetworkModification` called `RemoveFeederBay`. Hence, replace
```java
connectable.remove(true);
```
with
```java
new RemoveFeederBay(connectable.getId()).apply(network);
```