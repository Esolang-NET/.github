# Esolang‑NET

Esolang‑NET is a collection of high‑quality, engineering‑focused implementations of esoteric programming languages for .NET.  
Each project provides a clean architecture, a unified execution model, and optional Roslyn Source Generators for high‑performance code generation.

The goal of Esolang‑NET is to make esolangs *practical* to use in modern .NET applications—without sacrificing correctness, performance, or maintainability.

---

## Projects

### 🧰 Abstractions — *Esolang.\*.Abstractions*
Shared contracts and I/O adapters used across all Esolang‑NET language implementations (`Esolang.Processor.Abstractions`, `Esolang.Processor.Extensions.IO`, `Esolang.Generator.Abstractions`, `Esolang.Interpreter.Abstractions`).  
Repository: https://github.com/Esolang-NET/Abstractions

### 🧩 Piet — *Esolang.Piet*
A fully‑featured .NET implementation of the Piet (and Piet++) esolang, including a high‑performance parser, processor, Native AOT CLI (`dotnet-piet`), MCP server (`dotnet-piet-mcp`), and Roslyn Source Generator.  
Repository: https://github.com/Esolang-NET/Piet

### 🧱 Funge‑98 — *Esolang.Funge*
A modular and extensible .NET implementation of the Funge‑98 family, including a parser, processor, Native AOT CLI (`dotnet-funge`), MCP server (`dotnet-funge-mcp`), Roslyn Source Generator, and modular fingerprint packages (`Esolang.Funge.Fingerprints.*` / `Esolang.Funge.Fingerprints`).  
Repository: https://github.com/Esolang-NET/Funge

### ➕➖ Brainfuck — *Esolang.Brainfuck*
A mature and optimized .NET implementation of Brainfuck, featuring an event‑based processor, Native AOT CLI (`dotnet-brainfuck`), MCP server (`dotnet-brainfuck-mcp`), and Roslyn Source Generator.  
Repository: https://github.com/Esolang-NET/Brainfuck

---

## MCP Servers

Each language also ships an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server as a separate Native AOT dotnet tool, so AI coding agents can execute esolang programs and verify the results themselves. Each server exposes a single run tool over stdio, with server‑enforced limits on source size, input, output, and execution time.

| Language | NuGet package | Tool | MCP Registry |
|---|---|---|---|
| Brainfuck | [`dotnet-brainfuck-mcp`](https://www.nuget.org/packages/dotnet-brainfuck-mcp) | `brainfuck_run` | `io.github.Esolang-NET/brainfuck-mcp` |
| Piet / Piet++ | [`dotnet-piet-mcp`](https://www.nuget.org/packages/dotnet-piet-mcp) | `piet_run` | `io.github.Esolang-NET/piet-mcp` |
| Funge‑98 | [`dotnet-funge-mcp`](https://www.nuget.org/packages/dotnet-funge-mcp) | `funge_run` | `io.github.Esolang-NET/funge-mcp` |

All three are listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/) and can be launched without installation via `dnx`:

```bash
dnx dotnet-brainfuck-mcp --yes
```

An introduction article (in Japanese) is available on Qiita: https://qiita.com/juner/items/2c99c7579a344cfeef8a

---

## Architecture & Repository Dependencies

All three language repositories depend on the shared `Esolang.*.Abstractions` NuGet packages from [Abstractions](https://github.com/Esolang-NET/Abstractions).  
In addition, [Funge](https://github.com/Esolang-NET/Funge) defines `Esolang.Funge.Abstractions` specifically for Funge‑98 fingerprint extension contracts (`IFingerprint`, `IFungeExecutionContext`, etc.) consumed by its fingerprint packages.

```mermaid
flowchart TB
    Abs["Esolang-NET/Abstractions\n(Esolang.Processor.Abstractions,\nEsolang.Generator.Abstractions,\nEsolang.Interpreter.Abstractions,\nEsolang.Processor.Extensions.IO)"]

    BF["Esolang-NET/Brainfuck\nParser / Processor / Generator / dotnet-brainfuck / dotnet-brainfuck-mcp"]
    Piet["Esolang-NET/Piet\nParser / Processor / Generator / dotnet-piet / dotnet-piet-mcp"]
    Funge["Esolang-NET/Funge\nParser / Processor / Generator / dotnet-funge / dotnet-funge-mcp"]
    FungeAbs["Esolang.Funge.Abstractions\n(Funge-98 Fingerprint Plugin API)"]
    FP["Esolang.Funge.Fingerprints.*\n(36+ Fingerprints & Meta-package)"]

    BF --> Abs
    Piet --> Abs
    Funge --> Abs
    Funge --> FungeAbs
    FP --> FungeAbs
```

### Version Compatibility

| Release Line | `Abstractions` | `Brainfuck` / `Piet` / `Funge` | Supported .NET TFMs |
|---|---|---|---|
| **v3.x** *(current)* | `3.x` | `3.x` | `net10.0`, `net11.0` (+ `netstandard2.0`/`netstandard2.1` on core libraries; CLI tools target `net11.0`) |
| **v2.x** *(legacy)* | `2.x` | `2.x` | `net8.0`, `net9.0`, `net10.0` (+ `netstandard2.0`/`netstandard2.1` on core libraries) |

---

## Design Principles

- **Unified execution model**  
  Shared abstractions for event‑based processors, I/O adapters (`TextReader`/`TextWriter`, `System.IO.Pipelines`), CLI interpreters, and Roslyn generators.

- **High‑performance Roslyn Source Generators**  
  Optional compile‑time code generation for maximum runtime speed.

- **Separation of concerns**  
  Parser, processor, runtime, CLI, and generator are cleanly isolated into independent packages.

- **Modern .NET architecture**  
  Nullable‑aware, AOT‑compatible, allocation‑conscious, and targeting .NET 10 / .NET 11 (with `netstandard2.0`/`netstandard2.1` support for core libraries and Native AOT CLI tools).

- **Engineering‑grade esolang implementations**  
  Not toys—real libraries designed for correctness and performance.

---

## License

All projects under Esolang‑NET are released under the MIT License.

---

## Contributing

Contributions, issue reports, and discussions are welcome.  
Esolang‑NET aims to provide the most robust esolang implementations available for .NET, and community feedback is valuable.
