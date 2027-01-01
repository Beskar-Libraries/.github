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
| **[Beskar.Pipelines](https://github.com/Beskar-Libraries/Beskar.Pipelines)** | Source-generated CQRS, streaming, and request pipeline engine. | Compile-time struct-continuation dispatch, NativeAOT-ready handlers, multi-assembly event fan-out, built-in HMAC auth, rate limiting, idempotency, caching, `System.IO.Pipelines` streaming, and ASP.NET Core, `Beskar.Mqtt`, `Beskar.Audit`, and `Beskar.FeatureFlags` adapters. |
| **[Beskar.Secrets](https://github.com/Beskar-Libraries/Beskar.Secrets)** | Zero-allocation secret management and envelope encryption engine. | `[SecretSection]` source generation, AEAD envelopes with O(1) DEK rewrap, Shamir-sealed file vaults, least-privilege glob ACLs, OS-pinned memory, KMS/DPAPI auto-unseal, and SQLite/PostgreSQL, `Beskar.Mqtt`, ASP.NET Core, and `Beskar.Audit` adapters. |
| **[Beskar.Leases](https://github.com/Beskar-Libraries/Beskar.Leases)** | Zero-allocation distributed locking, fencing, and coordination engine. | `[LeaseCatalog]` source generation, monotonic 64-bit fencing tokens, writer-fair RW locks with atomic upgrade/downgrade, semaphores, re-entrant flows, leader election, distributed barriers, and SQLite, PostgreSQL, SQL Server, Raft, `Beskar.Mqtt`, and `Beskar.Audit` adapters. |
| **[Beskar.Localization](https://github.com/Beskar-Libraries/Beskar.Localization)** | Source-generated, zero-allocation localization and i18n engine. | `[LocalizationCatalog]` source generation from JSON/PO files, `IBufferWriter` UTF-16/UTF-8 formatting, full CLDR cardinal/ordinal plurals, ICU MessageFormat, RFC 9110 `Accept-Language` negotiation, pseudo-localization, and ASP.NET Core, Pages, `Beskar.Audit`, and `Beskar.Pipelines` adapters. |
| **[Beskar.Validation](https://github.com/Beskar-Libraries/Beskar.Validation)** | Source-generated, zero-allocation input and domain validation engine. | `[Validate]` source generation with 92 attributes, tri-state `Patch<T>` / `Optional<T>`, streaming RFC 7807 / RFC 9457 JSON, SSRF/ReDoS defenses, `IOptions<T>` validation, `Beskar.Memory` integration, and ASP.NET Core, `Beskar.Pipelines`, and `Beskar.Localization` adapters. |
| **[Beskar.Tokens](https://github.com/Beskar-Libraries/Beskar.Tokens)** | Zero-reflection authentication primitives and compile-time bitmask RBAC. | Prefixed API keys, span-based JWT (HS/ES/RS/PS/EdDSA/FIPS 204 `ML-DSA`), PASETO v3/v4, TOTP/HOTP & recovery codes, AES-256-GCM action tokens, RFC 9106 `Argon2id` hashing, `[PermissionSet]` 128/256/512-bit RBAC (`Beskar.Permissions`), and ASP.NET Core, EF Core, `Beskar.Secrets`, `Beskar.Pipelines`, and `Beskar.Audit` adapters. |
| **[Beskar.Storage](https://github.com/Beskar-Libraries/Beskar.Storage)** | Zero-reflection unified blob storage, routing, and media engine. | `[StorageBucket]` / `[MediaPreset]` source generation, Local Disk, In-Memory, and zero-SDK S3/R2/MinIO SigV4 stores, multi-store routing, magic-byte MIME security, HMAC/SigV4 presigning, Brotli/Zstd static assets, responsive media pipeline, and ASP.NET Core (REST + S3 gateway), SQLite, PostgreSQL, `Beskar.Audit`, and `Beskar.Leases` adapters. |
| **[Beskar.Cache](https://github.com/Beskar-Libraries/Beskar.Cache)** | Binary-only NativeAOT caching engine, client, and standalone server. | `[CacheKey]` and `[CacheCodec]` source generation, fixed 16 B binary wire protocol v1 with `uint32` CorrelationId multiplexing, 22 inline .NET primitives (`0 B` array alloc), checked atomic `INumber<T>` math across 14 numeric types, sharded SIEVE + P2C eviction, single-RTT 64-bit CAS/CAD, tiered L1+L2 caching, single-flight coalescing, standalone `beskar-cache` TCP/TLS host, and `Beskar.Mqtt` L1 invalidation adapter. |
| **[Beskar.Money](https://github.com/Beskar-Libraries/Beskar.Money)** | Exact fixed-point money, penny-safe allocation, and FX engine. | Blittable 16-byte `Money` (`Int64`) and 32-byte `BigMoney` (`Int128`), O(1) 165-currency ISO 4217 `[FastEnum]` registry, checked minor-unit and basis-point math, stack-first `MoneyAllocator` (Hamilton `LargestRemainder` and `DeterministicRoundRobin`), immutable SHA-256-fingerprinted `FxRateSnapshot` with exact rational direct/inverse/pivot triangulation, NativeAOT JSON & UTF-8 formatting, and `Beskar.Validation`, `Beskar.Audit`, `Beskar.Mqtt` (HMAC-SHA256 cluster sync), and EF Core adapters. |
| **[Beskar.Time](https://github.com/Beskar-Libraries/Beskar.Time)** | Span-first, nanosecond-precision temporal, DST, and scheduling engine. | Blittable 16-byte `Int128` `Instant`, `Duration`, `LocalDate`, `LocalTime`, `OffsetDateTime`, and `ZonedDateTime`, O(log N) IANA DST transitions with explicit `Strict`/`Lenient` gap resolution, lock-free timer-refreshed `CoarseClock` and deterministic `FakeClock`, `ClockDriftMonitor`, `TARGET2`/`DE`/`US` business holiday calendars and SLA working-hours math, DST-safe `CronSchedule` & `RecurrenceRule`, pooled `IntervalAlgebra`, RFC 9557/9110 UTF-8 codecs, and `Beskar.Validation`, EF Core, ASP.NET Core, and `Beskar.Audit` adapters. |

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
