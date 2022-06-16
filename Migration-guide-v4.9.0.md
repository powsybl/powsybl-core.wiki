# PlatformConfig changes
- `PlatformConfig::moduleExists` and `PlatformConfig::getModuleConfig` have been deprecated, the `PlatformConfig::getOptionalModuleConfig` should be used instead.
- Similary `ModuleConfigRepository::moduleExists` has been deprecated, please refer to the `Optional` returned by `ModuleConfigRepository::getModuleConfig`.
- `PlatformConfig::getConfigDir` now returns an `Optional<Path>` instead of a `Path`.