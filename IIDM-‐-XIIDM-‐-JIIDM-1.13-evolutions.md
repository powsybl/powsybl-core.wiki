# Features

## Generic Area

An Area is a geographical zone of a given type. It is composed of a collection of voltage levels, and a collection of area boundaries.

The area type is used to distinguish between various area concepts of different granularity. For instance: control areas, bidding zones, countries...

You can find more information on this feature in [the documentation](https://powsybl.readthedocs.io/projects/powsybl-core/en/latest/grid_model/network_subnetwork.html#area).

### Example, in XIIDM
Here is the XIIDM serialization of the generic area `"BidZoneName"` of type `"BiddingZone"`, with:
* one voltage level, of id `"VL1"`;
* two area boundaries:
  * on the terminal of the side one of `"L1"`, declared as AC;
  * on the dangling line `DL1`, declared as DC.

```xml
    <iidm:area id="BidZoneId" name="BidZoneName" areaType="BiddingZone">
        <iidm:voltageLevelRef id="VL1"/>
        <iidm:areaBoundary ac="true" type="terminalRef" id="L1" side="ONE"/>
        <iidm:areaBoundary ac="false" type="boundaryRef" id="DL1"/>
    </iidm:area>
```

Note that voltage level `"VL1"`, line `"L1"` and dangling line "`DL1`" have to be declared elsewhere in the IIDM. In this `iidm:area` block, only references to this elements are used.


## Support of condensers
TODO

### Example, in XIIDM
```xml
```