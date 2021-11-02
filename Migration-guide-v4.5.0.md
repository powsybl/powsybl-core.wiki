## Move connectable

From this release, any connectable can be moved through either `Terminal.NodeBreakerView::moveConnectable(int node, String voltageLevelId)` or `Terminal.BusBreakerView::moveConnectable(String busId, boolean connected)`, depending on the topology of the move destination. The moving line feature introduced in 4.4.0 directly in the `Line` interface has been removed.

## Add `IdentifiableType` enum

`IdentifiableType` has been introduced in this release. The method `Identifiable.getType()` returns the `IdentifiableType` for a given `Identifiable`. Hence, the method `Connectable.getType()`, inheriting from `Identifiable.getType()`, does not returun a `ConnectableType` anymore. Please also note that `ConnectableType` has been deleted. Use `IdentifiableType` instead.
