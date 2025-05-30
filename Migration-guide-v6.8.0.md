# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## Commons

## IIDM
### New parameter for ValidationUtil.validate

The `boolean throwException` parameter of `ValidationUtil.validate(...)` was replaced by an enum value.
If you used this method, you can use one of the following values:
- `ValidationUtil.ActionOnError.THROW_EXCEPTION`: throw an exception if an error is detected - corresponds to older `throwException` = `true`);
- `ValidationUtil.ActionOnError.LOG_ERROR`: report all the errors in the given reportNode and on the console - corresponds to older `throwException` = `false`);
- `ValidationUtil.ActionOnError.IGNORE`: ignore all the errors (no exception, no logs and no reports)

## Quality
### Equipments class' removal
Starting from this release, the previously deprecated `Equipments` class has been removed from iidm API. If you were using `getConnectionInfoInBusBreakerView(Terminal t)`, use the following code instead:
```java
connected = t.getBusBreakerView().getBus();
bus = Optional.ofNullable(t.getBusBreakerView().getBus()).orElse(t.getBusBreakerView().getConnectableBus());
```



<br/>




# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers


<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

## CGMES post processors' methods deprecation

If you called one of these methods, you should use their new signatures instead (old signatures are now deprecated):
- `CgmesAnalogPostProcessor.process(...)`
- `CgmesDiscretePostProcessor.process(...)`

They both now take a `Map<String, PropertyBag> idToBayBag` instead of a `PropertyBags bays`.

