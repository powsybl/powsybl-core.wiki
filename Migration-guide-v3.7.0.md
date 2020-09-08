# CGMES Import uses `CgmesSvMetadata` extension

An extension named `CgmesSvMetadata` is now used (and filled) during CGMES Import. In order not to make your CGMES Import fail, please check that the IIDM implementation you are using has an implementation of this extension. If you are using the default in-memory IIDM implementation, no action is required.