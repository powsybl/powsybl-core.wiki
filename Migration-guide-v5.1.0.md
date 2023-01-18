# Breaking changes

# `CgmesExportContext.ModelDescription`

`CgmesExportContext.ModelDescription` has been modified. It can now contain several IDs (corresponding to several files, for example during a CGM import). Now use `setIds(String...)` or `addId(String)` methods instead of `setId(String)`.