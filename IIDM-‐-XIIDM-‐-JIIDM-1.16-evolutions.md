# Renaming
## Dangling lines renaming
Starting from this version, the previously named "DanglingLine" equipment are named "BoundaryLine".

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

