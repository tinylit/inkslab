# CLAUDE.md

This file provides repository guidance for coding agents. Start with the [module selection guide](README.md#模块选择指南); use each linked module guide for public usage, and verify runtime behavior in the source and tests. The `docs/superpowers/` documents are historical, not current implementation instructions.

## Commands

```bash
# Build entire solution
dotnet build

# Run all tests
dotnet test

# Run tests for a specific module
dotnet test tests/Inkslab.Tests
dotnet test tests/Inkslab.Map.Tests

# Run a single test class or method
dotnet test tests/Inkslab.Tests --filter "FullyQualifiedName~ClassName"
dotnet test tests/Inkslab.Tests --filter "FullyQualifiedName~ClassName.MethodName"

# Pack all NuGet packages to .nupkgs/
./build.ps1
```

[Directory.Build.props](Directory.Build.props) treats warnings as errors and selects C# 9 by default, 10 for `net6.0`, 12 for `net8.0`, and 14 for `net10.0`. See [global.json](global.json) for SDK selection and [build prerequisites](README.md#构建与发布) for test runtimes.

## Architecture

Inkslab is a modular .NET infrastructure framework. Package target frameworks and shared version are defined by the project files and `Directory.Build.props`; the current documented targets are `net461`, `netstandard2.1`, `net6.0`, `net8.0`, and `net10.0` (verify individual project files before relying on a target).

### Core pattern: `SingletonPools` + `IStartup` + `XStartup`

Config, JSON, and Map follow this pattern. DI configures `IServiceCollection`; Net exposes a request factory rather than registering it through `XStartup`.
1. A **contract interface** lives in `src/Inkslab/` (e.g. `IJsonHelper`, `IMapper`, `IConfigHelper`).
2. A **static facade** in `src/Inkslab/` delegates to `SingletonPools.Singleton<TService>()` (e.g. `JsonHelper`, `Mapper`).
3. A **default implementation** lives in the corresponding sub-package (e.g. `Inkslab.Json`, `Inkslab.Map`).
4. An **`IStartup`** implementation in that package auto-registers the default impl via `SingletonPools.TryAdd<TService, TImpl>()` when `XStartup.DoStartup()` scans the assembly.

`XStartup` sorts discovered `IStartup` implementations by `Code` ascending, then `Weight` descending within the same `Code`. Only one startup per `Code` group runs (the highest-weight winner). This allows replacing defaults: provide a custom `IStartup` with the same `Code` but a higher `Weight`.

[`SingletonPools`](src/Inkslab/SingletonPools.cs) uses `Lowest < Normal < Delegation < Designation`. Equal-priority registrations can replace a pending factory, so use an instance or factory to outrank a default type mapping. Once a service instance is created, later registrations cannot replace it. Register custom implementations before startup and before first facade access.

### Module map

| Module | Contract in `Inkslab` | Default impl | Key types |
|--------|----------------------|--------------|-----------|
| Core | — | `src/Inkslab/` | `SingletonPools`, `XStartup`, `KeyGen`, `AssemblyFinder`, `PagedList<T>`, `LazyList<T>` |
| [Config](Inkslab.Config.md) | `IConfigHelper` | `src/Inkslab.Config/` | `"key:path".Config<T>()` via `StringExtensions` |
| [JSON](Inkslab.Json.md) | `IJsonHelper` | `src/Inkslab.Json/` (Newtonsoft.Json) | `JsonHelper.ToJson`, `JsonHelper.Json<T>` |
| [Map](Inkslab.Map.md) | `IMapper` | `src/Inkslab.Map/` | `Mapper.Map<T>`, `MapperInstance`, `Profile`, `IProfile` |
| [DI](Inkslab.DI.md) | — | `src/Inkslab.DI/` | `IServiceCollection.DependencyInjection(options)` |
| [Net](Inkslab.Net.md) | — | `src/Inkslab.Net/` | `RequestFactory.Create`, `IRequestFactory` |

### `Inkslab.Map` internals

The mapper is expression-tree-based and compiled at first use. Customisation entry point:
- Implement `Profile` and call `Map<TSource, TDest>()` or `New<TSource, TDest>(expr)`.
- Supported per-property operations: `Map`, `From`, `Constant`, `Ignore`, `Include`, `Profile`.
- `MapperInstance` is a scoped `Profile` — create with `using var instance = new MapperInstance()`, configure, then call `instance.Map<T>(src)`.

### `Inkslab.DI` internals

Extends `IServiceCollection` with `DependencyInjection(DependencyInjectionOptions)`, returning `IDependencyInjectionServices` for chained calls:
- `SeekAssemblies(pattern)` — discover assemblies.
- `ConfigureByDefined()` — run `IConfigureServices` implementations found in scanned assemblies.
- `ConfigureByAuto()` — register by `[Singleton]` / `[Scoped]` / `[Transient]` attributes on classes.
- `ConfigureByExamine(predicate)` — custom type filter.

`[Export(Many = true)]` (or `[Singleton(Many = true)]` etc.) registers the class against all its interfaces rather than just the closest one.

### Annotations (`src/Inkslab/Annotations/`)

Used across modules for metadata without package dependencies:
- `[Export]` / `[Import]` — DI convention markers (base for `[Singleton]`, `[Scoped]`, `[Transient]`).
- `[Ignore]` — skip field/property in mapping or JSON.
- `[Match]` / `[Mismatch]` — named regex group selection in `AdapterSugar`.
- `[JsonProperty]` — JSON property naming override.

### Key generation (`src/Inkslab/Keys/`)

Default is snowflake (`SnowflakeFactory`). Customise via `SingletonPools.TryAdd(new KeyOptions(workerId, datacenterId))` before `DoStartup()`.

### Collections (`src/Inkslab/Collections/`)

`Lru<TKey,TValue>` and `Lfu<TKey,TValue>` are thread-safe. Both implement `IEliminationAlgorithm<T>`. The `Lfu` implementation uses a frequency-list with pool-based node management for lower GC pressure.
