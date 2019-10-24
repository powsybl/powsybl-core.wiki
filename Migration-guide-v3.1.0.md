## ValidationWriterFactory::create with a TableFormatterConfig argument

The recently added (in powsybl 2.5.0) `ValidationWriterFactory::create` method which takes a `TableFormatterConfig` argument has been removed. The deprecated overload of `ValidationWriterFactory::create` which does *not* take a `TableFormatterConfig` argument has been undeprecated and should be reused instead.