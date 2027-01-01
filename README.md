# Api.Prototyping

[![Build & Pack](https://github.com/D9bolic/D9bolic.Api.Prototyping/actions/workflows/build.yml/badge.svg)](https://github.com/D9bolic/D9bolic.Api.Prototyping/actions/workflows/build.yml)

**Prototype accelerators: source generators that erase CRUD boilerplate and typed configuration from a single annotation.**

Two Roslyn generators that remove the hand-written plumbing every small API would otherwise carry:

- **`D9bolic.API.Prototyping.CRUD`** — put `[Table]` on an entity class and get repository, service, controller, DbContext factory and DI wiring generated for you.
- **`D9bolic.Generator.Configuration`** — declare a configuration interface whose members are annotated with source attributes (`[AppSetting]`, `[EnvironmentVariable]`, ...) and get a typed, validated settings class generated from appsettings / environment variables at build time.

Part of the [D9bolic](https://github.com/D9bolic) suite. See [`../Api.Client/docs/Generator.md`](https://github.com/D9bolic/D9bolic.Api.Client/blob/main/docs/Generator.md) for the combined generator reference.

## API.Prototyping.CRUD

Annotate an entity, get a full data-access + API slice:

```csharp
[Table]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

On build the generator emits, per entity: a repository (over `GenericSqlRepository<>`), a service interface + implementation, a controller, a DbContext factory, and an extension method that wires everything up:

```csharp
services.AddGeneratedCRUD(options => options.UseSqlServer(connectionString));
```

That call registers the `DbContext`, ambient `DbContextScope` infrastructure (`IDbContextScopeFactory`, `IAmbientDbContextLocator`) and all generated repositories/services — no manual DI list to maintain.

## Generator.Configuration

Declare the shape of your settings once as an interface; every member must carry a source attribute:

```csharp
public interface IMySettings
{
    [AppSetting("ConnectionStrings:Default")]
    string ConnectionString { get; }

    [EnvironmentVariable("LOG_LEVEL")]
    LogLevel Level { get; }
}
```

The incremental generator produces the concrete settings class, reading values from `appsettings.json` and environment variables, with `[DefaultValue]` fallbacks and pluggable serialization.

### Plugins

- Mark an assembly with `[ConfigPlugin]` to register it as a configuration plugin.
- Implement `ISerializationPlugin` to teach the generator how to parse/format custom types (priority-ordered; e.g. `UriSerializer` ships built in), or `ISourcePlugin` to contribute generated members.

## Build

```powershell
dotnet restore Api.Prototyping.sln
dotnet build Api.Prototyping.sln -p:SkipServiceCommands=true
```

Cross-repository dependencies are declared as git submodules (see `.gitmodules`).
