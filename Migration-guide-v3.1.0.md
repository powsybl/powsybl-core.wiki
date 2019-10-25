## ValidationWriterFactory::create with a TableFormatterConfig argument

The recently added (in powsybl 2.5.0) `ValidationWriterFactory::create` method which takes a `TableFormatterConfig` argument has been removed. The deprecated overload of `ValidationWriterFactory::create` which does *not* take a `TableFormatterConfig` argument has been undeprecated and should be reused instead.

## Move AFS-based classes into new modules

Add following module in dependencies if using `ActionScript`.
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-action-dsl-afs</artifactId>
  <version>3.1.0</version>
</dependency>
```
Add following module in dependencies if using `ContingencyStore`.
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-contingency-afs</artifactId>
  <version>3.1.0</version>
</dependency>
```
And the old module `powsybl-scripting` is replaced by `powsybl-scripting-afs` and `powsybl-scripting-extension`.

## Change path separator in `powsybl_config_dirs`

The path separator 