# Features

## Properties on calculated buses

In voltage level in node/breaker topology, we export in `XIIDM` format buses as
````
<iidm:bus v="234.40912" angle="0.0" nodes="0,1,2,3,4"/>
````
These are called calculated buses. From this `IIDM` version, properties associated to these buses are exported. This will lead to something like:
````
<iidm:bus v="234.40912" angle="0.0" nodes="0,1,2,3,4">
      <iidm:property name="key_test" value="value_test"/>
</iidm:bus>
```` 