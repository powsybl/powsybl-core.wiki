# Breaking changes

## IIDM

### Automation systems: Overload management systems

If you had define your own IIDM implementation, you should implement the following methods:
- in your `Network` implementations:
  - `Iterable<OverloadManagementSystem> getOverloadManagementSystems()`;
  - `Stream<OverloadManagementSystem> getOverloadManagementSystemStream()`;
  - `int getOverloadManagementSystemCount()`;
  - `OverloadManagementSystem getOverloadManagementSystem(String id)`;
- in your `Substation` implementation:
  - `OverloadManagementSystemAdder newOverloadManagementSystem()`;
  - `Iterable<OverloadManagementSystem> getOverloadManagementSystems()`;
  - `Stream<OverloadManagementSystem> getOverloadManagementSystemStream()`;
  - `int getOverloadManagementSystemCount()`.


# Quality

## Runtime dependencies

TODO or delete


## Deprecated methods clean-up

TODO or delete

The following deprecated methods have been deleted:

* `TODO()`

The following deprecated enum types have been deleted:

* `TODO`