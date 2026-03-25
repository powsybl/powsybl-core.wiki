# Renaming
## Dangling lines renaming
Starting from this version, the previously named "DanglingLine" equipment are named "BoundaryLine".

As a consequence, in the XIIDM and JIIDM files, these elements are now exported with the `boundaryLine` tag.

## Shunt compensator export name
In the previous IIDM versions, shunt compensators were exported with the `shunt` tag in XIIDM and JIIDM.  
Starting from this version, they are exported with the `shuntCompensator` tag.



# Features

## Multiple active operational limits groups

Starting from this IIDM version, several operational limits groups can be active on the same side of the same equipment.

The API is done such that calls to methods that are supposed to work with a single selected operational limit groups per side still work as expected. This includes the following methods:
-  `setSelectedOperationalLimitsGroup(String id)` will deselect all other selected groups and select the group corresponding to the provided ID. After this call, that group is the only selected group.
- `cancelSelectedOperationalLimitsGroup()` would previously deselect the only selected group. It now deselects all the selected groups.
- `getSelectedOperationalLimitsGroupId` and `getSelectedOperationalLimitsGroup` return the last selected group id / the group itself respectively. If this group is later unselected, another call of either of those methods should return the id / grouo that was the last selected before (if it is still selected), and so on...

Code that does not use multiple operational limits group selected at the same is expected to still be working with the same result.

In the XIIDM and JIIDM files, the simple String attributes `selectedOperationalLimitsGroupId...` are now replaced by new attributes `selectedOperationalLimitsGroupIds...` (note the final 's') containing a list of Strings. In the XIIDM case, this list is a CSV-like String were the different elements are comma-separated (if an element has commas, they are escaped).

## Increased support of properties

IIDM "inner" objects implementing the following interfaces can now have properties:
- `AreaBoundary`
- `ExponentialLoadModel`
- `OperationalLimits`
- `OverloadManagementSystem.Tripping`
- `ReactiveCapabilityCurve`
- `ReactiveCapabilityCurve.Point`
- `ShuntCompensatorLinearModel`
- `ShuntCompensatorNonLinearModel`
- `ShuntCompensatorNonLinearModel.Section`
- `TapChanger`
- `TapChangerStep`
- `TemporaryLimit`
- `ZipLoadModel`