## LoadFlowParameters version has been changed to version 1.2

The attribute `t2wtSplitShuntAdmittance` has been renamed as only one flag is used for all transformers (twoWindings and threeWindings).
`t2wtSplitShuntAdmittance` is now `twtSplitShuntAdmittance`

The `isT2wtSplitShuntAdmittance` and `setT2wtSplitShuntAdmittance`  methods are now `isTwtSplitShuntAdmittance` and `setTwtSplitShuntAdmittance` <br>

The previous methods `isT2wtSplitShuntAdmittance` and `setT2wtSplitShuntAdmittance` have been kept as deprecated. <br>

The current behavior is: <br>
JSON configuration files recorded with previous version (`1.1`) and previous attribute tag (`t2wtSplitShuntAdmittance`)  are supported and read. <br>
JSON configuration files will always serialize using the current version (`1.2`) and the current attribute (`twtSplitShuntAdmittance`)

## Migration of `CgmesModelExtension` extension

The `CgmesModelExtension` has been migrated to the new Extension API. Note that:
```java
CgmesModelExtension cgmesModelExtension = new CgmesModelExtension(cgmesModel, cgmesUpdate);
network.addExtension(cgmesModelExtension);
```
will not work anymore. Please replace it by:
```java
network.newExtension(CgmesModelExtensionAdder.class).withModel(cgmesModel).withUpdate(cgmesUpdate).add();
```