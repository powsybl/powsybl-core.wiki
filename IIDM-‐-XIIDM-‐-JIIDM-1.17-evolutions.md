# Features

## DC switches with resistance
Resistance of breakers are essential to analyze losses as well as security in AC/DC load flow analyses. For this purpose, the v1.17 IIDM version introduces a new `r` attribute on the switches of the DC model.  
By default, its value is set to `0.0`.  
This attribute is shared between the network's variants.  

## Permanent limit names
The v1.17 IIDM version introduces a new `permanentLimitName` attribute to the operational limits. By default it is set to `permanent` and in that case, it is not exported in the X/J/BIIDM file.  
This attribute is especially useful when several limits groups are active on the same equipment and side.