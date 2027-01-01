<p align="center">
   <img src="https://raw.githubusercontent.com/Beskar-Libraries/.github/main/beskar-libraries-banner.png" alt="Beskar Libraries" width="100%" />
</p>

# Beskar for .NET

**High-performance, low-allocation, dependency-free libraries built for modern .NET and C#.**

Beskar is a modular suite of foundational .NET libraries engineered for scenarios where every microsecond and byte matters. Designed around `System.IO.Pipelines`, `Span<T>`, zero-copy parsing, and Roslyn incremental source generators, every library in the suite eliminates unnecessary heap allocations and external runtime dependencies.

---

## What Beskar Stands For

**Beskar** treats performance, memory discipline, and code craftsmanship as one art.

* **B - Byte-Exact:** Memory treated as a first-class resource; stack buffers, pooled owners, and zero wasted allocations.
* **E - Elegant:** High performance without pointer soup; clean, idiomatic APIs that read with clarity and grace.
* **S - Span-First:** Built around `Span<T>`, pipelines, and compile-time code generation from the ground up.
* **K - Known-Cost:** Deterministic execution with no hidden allocations, reflection magic, or surprise GC pauses.
* **A - AOT-Native:** Reflection-free, trim-safe, and engineered for modern .NET NativeAOT performance.
* **R - Refined:** Software shaped as craft; minimal, disciplined, and stripped of everything non-essential.

---

## Libraries in the Suite

| Library | Description | Key Capabilities |
| :--- | :--- | :--- |
| **[Beskar.Networking](https://github.com/Beskar-Libraries/Beskar.Networking)** | Pipeline-based networking stack for .NET. | Transport-agnostic TCP, WebSockets, QUIC, UDP, UDS, Named Pipes, and In-Memory; MQTT v3.1.1 & v5.0 broker/client; Raft consensus; reliable multi-channel UDP; OpenTelemetry metrics. |
| **[Beskar.Markdown](https://github.com/Beskar-Libraries/Beskar.Markdown)** | Zero-copy Markdown parser and HTML renderer. | CommonMark parsing with `Span<T>` and stack buffers, extensible AST nodes, frontmatter, header slugs, template variables, and code interception. |
| **[Beskar.Memory](https://github.com/Beskar-Libraries/Beskar.Memory)** | Low-allocation memory primitives and code-gen utilities. | Stack and pooled memory owners, lock-free object pools, ring buffers, hardware bitsets, binary readers/writers, and Roslyn source generator helpers. |
| **[Beskar.Audit](https://github.com/Beskar-Libraries/Beskar.Audit)** | Source-generated auditing and compliance framework. | `[AuditEvent]` and `[AuditDiff]` source generation, SHA-256 hash chains with HMAC/ECDSA checkpoints, AES-256-GCM crypto-shredding, time-travel replay, SIEM exports, and EF Core, PostgreSQL, and `Beskar.Mqtt` adapters. |
| **[Beskar.FeatureFlags](https://github.com/Beskar-Libraries/Beskar.FeatureFlags)** | Source-generated feature flags and live configuration engine. | `[FlagSet]`, `[FeatureFlag]`, and `[LiveConfig]` source generation, lock-free `FrozenDictionary` reads, deterministic rollouts, targeting rules, SemVer matching, kill switches, and file, EF Core, `Beskar.Mqtt`, and `Beskar.Audit` adapters. |
| **[Beskar.Pipelines](https://github.com/Beskar-Libraries/Beskar.Pipelines)** | Source-generated CQRS and request pipeline engine. | Struct-continuation dispatch, NativeAOT handlers, event fan-out, HMAC auth, rate limiting, streaming, and ASP.NET Core, `Beskar.Mqtt`, and `Beskar.Audit` adapters. |
| **[Beskar.Secrets](https://github.com/Beskar-Libraries/Beskar.Secrets)** | Zero-allocation secret management and envelope encryption. | `[SecretSection]` source generation, AEAD envelopes with O(1) DEK rewrap, Shamir-sealed vaults, KMS/DPAPI auto-unseal, and SQL, `Beskar.Mqtt`, and `Beskar.Audit` adapters. |
| **[Beskar.Leases](https://github.com/Beskar-Libraries/Beskar.Leases)** | Distributed locking, fencing, and coordination engine. | `[LeaseCatalog]` source generation, monotonic 64-bit fencing tokens, RW locks, semaphores, leader election, barriers, and SQLite, PostgreSQL, SQL Server, Raft, and MQTT backends. |
| **[Beskar.Localization](https://github.com/Beskar-Libraries/Beskar.Localization)** | Source-generated, zero-allocation localization engine. | `[LocalizationCatalog]` from JSON/PO files, direct UTF-8/UTF-16 formatting, CLDR plurals, ICU MessageFormat, `Accept-Language` negotiation, and ASP.NET Core and Pipelines adapters. |
| **[Beskar.Validation](https://github.com/Beskar-Libraries/Beskar.Validation)** | Source-generated input and domain validation engine. | `[Validate]` source generation, tri-state `Patch<T>` / `Optional<T>`, streaming RFC 9457 JSON, `IOptions<T>` checks, and ASP.NET Core, Pipelines, and Localization adapters. |
| **[Beskar.Tokens](https://github.com/Beskar-Libraries/Beskar.Tokens)** | Zero-reflection auth primitives and bitmask RBAC. | Prefixed API keys, JWT (incl. `ML-DSA`), PASETO v3/v4, TOTP/HOTP, `Argon2id`, `[PermissionSet]` bitmask RBAC (`Beskar.Permissions`), and ASP.NET Core, EF Core, and Audit adapters. |
| **[Beskar.Storage](https://github.com/Beskar-Libraries/Beskar.Storage)** | Unified blob storage, routing, and media engine. | `[StorageBucket]` source generation, Local Disk and zero-SDK S3 SigV4 stores, magic-byte MIME checks, Brotli/Zstd static assets, media pipeline, and SQL/ASP.NET Core adapters. |
| **[Beskar.Cache](https://github.com/Beskar-Libraries/Beskar.Cache)** | Binary-only NativeAOT cache engine, client, and server. | `[CacheKey]` / `[CacheCodec]` source gen, 16 B binary protocol, 22 inline primitives, atomic `INumber<T>` math, SIEVE eviction, tiered L1+L2, standalone host, and MQTT invalidation. |
| **[Beskar.Money](https://github.com/Beskar-Libraries/Beskar.Money)** | Exact fixed-point money, allocation, and FX engine. | 16 B `Money` (`Int64`) and 32 B `BigMoney` (`Int128`), ISO 4217 registry, penny-safe splits, SHA-256 FX snapshots with triangulation, and Validation, Audit, MQTT, and EF Core adapters. |
| **[Beskar.Time](https://github.com/Beskar-Libraries/Beskar.Time)** | Span-first nanosecond temporal, DST, and SLA engine. | `Int128` `Instant` and `ZonedDateTime`, O(log N) IANA DST, lock-free `CoarseClock`, holiday SLA calendars, DST-safe Cron, `IntervalAlgebra`, and Validation, EF Core, and ASP.NET adapters. |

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
Beskar.Secrets
Beskar.Leases
Beskar.Localization
Beskar.Validation
Beskar.Tokens
Beskar.Storage
Beskar.Cache
Beskar.Money
Beskar.Time
```

## License
All repositories in the Beskar suite are source-available under the [MIT + No Capture License (MITNC-1.1)](https://github.com/the-shop/mitnc) unless otherwise noted in an individual repository. Commercial use, forks, and redistribution are free for everyone who is not an Excluded Party under MITNC-1.1.

Disclaimer: Beskar is an independent source-available software project and is not affiliated with, endorsed by, or sponsored by The Walt Disney Company or Lucasfilm Ltd.
