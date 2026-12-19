<p align="center">
   <img src="https://raw.githubusercontent.com/Beskar-Libraries/.github/main/beskar-libraries-banner.png" alt="Beskar Libraries" width="100%" />
</p>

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
| **[Beskar.Audit](https://github.com/Beskar-Libraries/Beskar.Audit)** | High-performance, source-generated auditing and compliance framework for modern .NET. | Compile-time `[AuditEvent]` and `[AuditDiff]` Roslyn source generation, per-scope SHA-256 hash chains with HMAC/ECDSA P-256 checkpoints, AES-256-GCM GDPR crypto-shredding, compile-time localization, batched hydration, time-travel replay, anomaly detection, SIEM exports, and pluggable file, EF Core, PostgreSQL `COPY`, and `Beskar.Mqtt` adapters. |
| **[Beskar.FeatureFlags](https://github.com/Beskar-Libraries/Beskar.FeatureFlags)** | High-performance, source-generated feature flags and live configuration engine for modern .NET. | Compile-time `[FlagSet]`, `[FeatureFlag]`, and `[LiveConfig]` Roslyn source generation, lock-free `FrozenDictionary` reads, deterministic Murmur3/FNV-1a rollouts, targeting rules, SemVer 2.0 matching, schedules, prerequisites, per-flag and global kill switches, OpenTelemetry metrics, and pluggable JSON file, environment, EF Core, `Beskar.Mqtt` v5.0 cluster sync, and `Beskar.Audit` adapters. |
| **[Beskar.Pipelines](https://github.com/Beskar-Libraries/Beskar.Pipelines)** | High-performance, source-generated CQRS, streaming, and request pipeline engine for modern .NET. | Compile-time Roslyn struct-continuation dispatch, NativeAOT-ready zero-reflection executors, cross-assembly modular monolith composition and event fan-out, built-in HMAC-SHA256 auth, localization, validation, rate limiting, concurrency bulkheads, response caching, idempotency, retries/timeouts, OpenTelemetry metrics, zero-copy `System.IO.Pipelines` streaming, and pluggable ASP.NET Core (`[HttpEndpoint]`, raw Kestrel pipes, SSE), `Beskar.Mqtt` v5.0 cluster sync, `Beskar.Audit`, and `Beskar.FeatureFlags` adapters. |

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
Beskar.Networking
Beskar.Markdown
Beskar.Memory
Beskar.Audit
Beskar.FeatureFlags
Beskar.Pipelines
```

## License
All repositories in the Beskar suite are open-source under the MIT License unless otherwise noted in an individual repository. Everything is completely free to anyone.

Disclaimer: Beskar is an independent open-source software project and is not affiliated with, endorsed by, or sponsored by The Walt Disney Company or Lucasfilm Ltd.
