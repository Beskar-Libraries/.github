# Beskar for .NET

**High-performance, low-allocation, dependency-free libraries built for modern .NET and C#.**

Beskar is a modular suite of foundational .NET libraries engineered for scenarios where every microsecond and byte matters. Designed around `System.IO.Pipelines`, `Span<T>`, zero-copy parsing, and Roslyn incremental source generators, every library in the suite eliminates unnecessary heap allocations and external runtime dependencies.

---

## Libraries in the Suite

| Library | Description | Key Capabilities |
| :--- | :--- | :--- |
| **[Beskar.Networking](https://github.com/Beskar-Libraries/Beskar.Networking)** | High-performance, pipeline-based networking stack for modern .NET. | Transport-agnostic abstractions across TCP, WebSockets, QUIC, UDP, UDS, Named Pipes, and In-Memory; MQTT v3.1.1 & v5.0 broker/client; Raft consensus engine; reliable multi-channel UDP; built-in chaos engineering and OpenTelemetry metrics. |
| **[Beskar.Markdown](https://github.com/Beskar-Libraries/Beskar.Markdown)** | Zero-copy Markdown parser and HTML renderer. | CommonMark-compliant parsing built on `Span<T>` and stack-allocated buffers, extensible AST nodes, frontmatter support, sluggable headers, template variables, and code interception. |
| **[Beskar.Memory](https://github.com/Beskar-Libraries/Beskar.Memory)** | Low-allocation memory primitives and code-generation utilities. | Stack-only and heap-safe memory owners, lock-free object pools, ring buffers, hardware-accelerated bitsets, zero-allocation binary readers/writers, and Roslyn incremental source generator helpers. |

---

## Core Design Principles

* **Zero / Near-Zero Allocations:** Hot paths rely on `Span<T>`, `ReadOnlySpan<T>`, `ArrayPool<T>`, and `System.IO.Pipelines` to keep Garbage Collector pressure near zero.
* **Zero External Dependencies:** Libraries depend only on modern .NET runtime APIs and sibling `Beskar.*` packages.
* **Modern C# & .NET Native:** Built to take full advantage of the latest .NET runtime optimizations, `INumber<T>`, alternate dictionary lookups, and compile-time source generation.
* **Battle-Tested:** Backed by extensive unit, specification, and benchmark suites across every module.

---

## Quick Start

Install any library directly from NuGet:

```bash
dotnet add package Beskar.Networking
dotnet add package Beskar.Markdown
dotnet add package Beskar.Memory
```

## License
All repositories in the Beskar suite are source-available under the [MIT + No Capture License (MITNC-1.1)](https://github.com/the-shop/mitnc) unless otherwise noted in an individual repository.

Disclaimer: Beskar is an independent source-available software project and is not affiliated with, endorsed by, or sponsored by The Walt Disney Company or Lucasfilm Ltd.
