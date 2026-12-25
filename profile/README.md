# Esolang‑NET

Esolang‑NET is a collection of high‑quality, engineering‑focused implementations of esoteric programming languages for .NET.  
Each project provides a clean architecture, a unified execution model, and optional Roslyn Source Generators for high‑performance code generation.

The goal of Esolang‑NET is to make esolangs *practical* to use in modern .NET applications—without sacrificing correctness, performance, or maintainability.

The current release is **v4.3.0**, aligned across Abstractions and all four language repositories. Highlights include turning state-token JSON back into a token in every CLI (`state --from-json`), and a security-minded breaking change in the Funge CLI: the host-access gates (`=`, `i`, `o`) are now disabled by default and enabled per gate with `--allow-*` flags (`--allow-all` for all three).

---

## Projects

### 🧰 Abstractions — *Esolang.\*.Abstractions*
Shared contracts and I/O adapters used across all Esolang‑NET language implementations (`Esolang.Processor.Abstractions`, `Esolang.Processor.Extensions.IO`, `Esolang.Generator.Abstractions`, `Esolang.Interpreter.Abstractions`).  
Repository: https://github.com/Esolang-NET/Abstractions

### 🧩 Piet — *Esolang.Piet*
A fully‑featured .NET implementation of the Piet (and Piet++) esolang, including a high‑performance parser, processor, Native AOT CLI (`dotnet-piet`), MCP server (`dotnet-piet-mcp`), and Roslyn Source Generator (generic methods supported since v4.2.0).  
Repository: https://github.com/Esolang-NET/Piet

### 🧱 Funge‑98 — *Esolang.Funge*
A modular and extensible .NET implementation of the Funge‑98 family, including a parser, processor, Native AOT CLI (`dotnet-funge`), MCP server (`dotnet-funge-mcp`), Roslyn Source Generator, and modular fingerprint packages (`Esolang.Funge.Fingerprints.*` / `Esolang.Funge.Fingerprints`). Since v4.1.0, every fingerprint instruction carries a description, browsable via the CLI `fingerprints` command and the MCP `funge_fingerprints` tool. Since v4.2.0, fingerprint assemblies declare themselves with `FingerprintExportAttribute`, and a consuming project can opt in with `<FungeAutoload>true</FungeAutoload>` to generate an `AutoLoadFingerprintCollection` (`CreateAll()` / `CreateSandboxSafe()`) instead of registering fingerprints by hand.  
Repository: https://github.com/Esolang-NET/Funge

### ➕➖ Brainfuck — *Esolang.Brainfuck*
A mature and optimized .NET implementation of Brainfuck, featuring an event‑based processor, Native AOT CLI (`dotnet-brainfuck`), MCP server (`dotnet-brainfuck-mcp`), and Roslyn Source Generator. Since v4.1.0 it also supports custom alphabets (presets such as Ook!, or any eight tokens) with shared defaults attributes. Since v4.2.0, custom alphabets are also accepted by the MCP tools (`syntax` / `alphabet` arguments) and selectable in the CLI with `--syntax-preset`, and the Source Generator can take its program from an external `.bf` file via `SourcePath`.  
Repository: https://github.com/Esolang-NET/Brainfuck

### ␣ Whitespace — *Esolang.Whitespace*
A .NET implementation of the Whitespace esolang — programs made only of space, tab, and linefeed — including a parser, processor, Native AOT CLI (`dotnet-whitespace`), MCP server (`dotnet-whitespace-mcp`), and Roslyn Source Generator (goto‑flat generated methods). Source can be written in visible‑notation alphabets (Raw / Stl / Symbols, or any three custom tokens) and is normalized at the parse boundary. Joined the family in v4.1.0.  
Repository: https://github.com/Esolang-NET/Whitespace

---

## MCP Servers

Each language also ships an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server as a separate Native AOT dotnet tool, so AI coding agents can execute esolang programs and verify the results themselves. Each server exposes run, step-debugging, and state-inspection tools over stdio (Piet also provides image/text conversion; Funge also provides a fingerprint catalog), with server‑enforced limits on source size, input, output, steps, and execution time. Execution can be paused and resumed across calls with a stateless `stateToken`, which is also interchangeable with the corresponding CLI. Since v4.2.0, a `stateToken` can also be inspected as compact JSON — via each CLI's `state` subcommand and the MCP `<language>_state` tools — without executing anything; since v4.3.0, the CLI can also turn that JSON (possibly edited) back into a token with `state --from-json`, subject to encode-time validation (for Funge, fingerprint-internal state is dropped with a warning unless `--force` is given, and MCP never restores it).

| Language | NuGet package | Tools | MCP Registry |
|---|---|---|---|
| Brainfuck | [`dotnet-brainfuck-mcp`](https://www.nuget.org/packages/dotnet-brainfuck-mcp) | `brainfuck_run`, `brainfuck_step`, `brainfuck_state` | `io.github.Esolang-NET/brainfuck-mcp` |
| Piet / Piet++ | [`dotnet-piet-mcp`](https://www.nuget.org/packages/dotnet-piet-mcp) | `piet_run`, `piet_step`, `piet_parse`, `piet_state` | `io.github.Esolang-NET/piet-mcp` |
| Funge‑98 | [`dotnet-funge-mcp`](https://www.nuget.org/packages/dotnet-funge-mcp) | `funge_run`, `funge_step`, `funge_fingerprints`, `funge_state` | `io.github.Esolang-NET/funge-mcp` |
| Whitespace | [`dotnet-whitespace-mcp`](https://www.nuget.org/packages/dotnet-whitespace-mcp) | `whitespace_run`, `whitespace_step`, `whitespace_state` | `io.github.Esolang-NET/whitespace-mcp` |

All four are listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/) and can be launched without installation via `dnx`:

```bash
dnx dotnet-brainfuck-mcp --yes
```

Since v4.1.2, each server is also distributed as per‑platform [MCP Bundles](https://github.com/modelcontextprotocol/mcpb) (`.mcpb`) attached to the language's GitHub Release — for example, `dotnet-brainfuck-mcp-v4.3.0-linux-x64.mcpb` — for one‑click installation in bundle‑capable MCP clients, with no .NET SDK required. Bundles are available for `win-x64`, `linux-x64`, `osx-x64`, and `osx-arm64`; pick the asset whose name ends with your platform's RID. The MCP Registry entries list both the NuGet package and the bundles. On platforms or architectures without a bundle, `dnx dotnet-<language>-mcp` runs the same server via NuGet instead. The bundles are unsigned; their integrity is covered by the SHA‑256 hashes registered in the MCP Registry and by GitHub build provenance attestations on the release assets.

An introduction article (in Japanese) is available on Qiita: https://qiita.com/juner/items/2c99c7579a344cfeef8a

---

## Standalone Executables (No .NET Required)

`dnx` and `dotnet tool install` require the .NET SDK. If you don't have .NET installed, each language's GitHub Release also provides standalone Native AOT executables for both the CLI interpreter and the MCP server — just download and run, no .NET runtime needed:

| Language | CLI | MCP server | Latest release |
|---|---|---|---|
| Brainfuck | `dotnet-brainfuck` | `dotnet-brainfuck-mcp` | [Brainfuck releases](https://github.com/Esolang-NET/Brainfuck/releases/latest) |
| Piet / Piet++ | `dotnet-piet` | `dotnet-piet-mcp` | [Piet releases](https://github.com/Esolang-NET/Piet/releases/latest) |
| Funge‑98 | `dotnet-funge` | `dotnet-funge-mcp` | [Funge releases](https://github.com/Esolang-NET/Funge/releases/latest) |
| Whitespace | `dotnet-whitespace` | `dotnet-whitespace-mcp` | [Whitespace releases](https://github.com/Esolang-NET/Whitespace/releases/latest) |

Executables are available for `win-x64`, `linux-x64`, `osx-x64`, and `osx-arm64` (for example, `dotnet-brainfuck-mcp-v4.3.0-linux-x64`). Piet downloads are `.zip` archives bundling the executable with its `libSkiaSharp` native library — extract them and keep both files in the same folder. On Linux, the executables require at most glibc 2.38 since v4.1.0 (Funge v4.0.0 required glibc 2.43; this was lowered to 2.34 in v4.0.1, and the Linux builds moved to a newer runner in v4.1.0, raising the floor to 2.38).

---

## Architecture & Repository Dependencies

All four language repositories depend on the shared `Esolang.*.Abstractions` NuGet packages from [Abstractions](https://github.com/Esolang-NET/Abstractions).  
In addition, [Funge](https://github.com/Esolang-NET/Funge) defines `Esolang.Funge.Abstractions` specifically for Funge‑98 fingerprint extension contracts (`IFingerprint`, `IFungeExecutionContext`, etc.) consumed by its fingerprint packages.

```mermaid
flowchart TB
    Abs["Esolang-NET/Abstractions\n(Esolang.Processor.Abstractions,\nEsolang.Generator.Abstractions,\nEsolang.Interpreter.Abstractions,\nEsolang.Processor.Extensions.IO)"]

    BF["Esolang-NET/Brainfuck\nParser / Processor / Generator / dotnet-brainfuck / dotnet-brainfuck-mcp"]
    Piet["Esolang-NET/Piet\nParser / Processor / Generator / dotnet-piet / dotnet-piet-mcp"]
    Funge["Esolang-NET/Funge\nParser / Processor / Generator / dotnet-funge / dotnet-funge-mcp"]
    WS["Esolang-NET/Whitespace\nParser / Processor / Generator / dotnet-whitespace / dotnet-whitespace-mcp"]
    FungeAbs["Esolang.Funge.Abstractions\n(Funge-98 Fingerprint Plugin API)"]
    FP["Esolang.Funge.Fingerprints.*\n(36+ Fingerprints & Meta-package)"]

    BF --> Abs
    Piet --> Abs
    Funge --> Abs
    WS --> Abs
    Funge --> FungeAbs
    FP --> FungeAbs
```

### Version Compatibility

| Release Line | `Abstractions` | `Brainfuck` / `Piet` / `Funge` / `Whitespace` | Supported .NET TFMs |
|---|---|---|---|
| **v4.3.0** *(current)* | `4.3.0` | `4.3.0` | `net10.0`, `net11.0` (+ `netstandard2.0`/`netstandard2.1` on core libraries; CLI tools target `net11.0`) |
| **v4.0–v4.1** | `4.0.x`–`4.1.x` | `4.0.x`–`4.1.x` | `net10.0`, `net11.0` (+ `netstandard2.0`/`netstandard2.1` on core libraries; CLI tools target `net11.0`) |
| **v3.x** *(previous)* | `3.x` | `3.x` | `net10.0`, `net11.0` (+ `netstandard2.0`/`netstandard2.1` on core libraries; CLI tools target `net11.0`) |
| **v2.x** *(legacy)* | `2.x` | `2.x` | `net8.0`, `net9.0`, `net10.0` (+ `netstandard2.0`/`netstandard2.1` on core libraries) |

v4.3.0 is aligned across all five repositories; the Abstractions 4.3.0 release carries no functional changes since 4.2.0 and exists to keep the family on a single version number.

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
