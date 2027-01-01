# D9bolic.Generator.Configuration

[![Build & Pack](https://github.com/D9bolic/D9bolic.Api.Prototyping/actions/workflows/build.yml/badge.svg)](https://github.com/D9bolic/D9bolic.Api.Prototyping/actions/workflows/build.yml)

Roslyn source generator that materialises configuration-driven scaffolding from a
declarative configuration model. Declare the shape of your settings once as an interface;
every member carries a source attribute (`[AppSetting]`, `[EnvironmentVariable]`, ...) and
the generator produces a typed, validated settings class reading values from appsettings /
environment variables at build time.

## Installation

```xml
<PackageReference Include="D9bolic.Generator.Configuration" Version="0.0.2" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
```

## Quick start

```csharp
public interface IMySettings
{
    [AppSetting("ConnectionStrings:Default")]
    string ConnectionString { get; }

    [EnvironmentVariable("LOG_LEVEL")]
    LogLevel Level { get; }
}
```

The incremental generator produces the concrete settings class with `[DefaultValue]`
fallbacks and pluggable serialization. Plugins: mark an assembly with `[ConfigPlugin]`,
implement `ISerializationPlugin` or `ISourcePlugin`.

Part of the [D9bolic](https://github.com/D9bolic) suite. MIT licensed.