# lgcorzo/sha256-simd

Maintained fork of [minio/sha256-simd](https://github.com/minio/sha256-simd). It applies security patches and maintenance fixes on top of upstream. Part of the [Dark Gravity](https://github.com/lgcorzo/rust_CACD_autonomous_factory) factory. License: Apache 2.0.


[![Go Action Status](https://github.com/lgcorzo/sha256-simd/workflows/Go/badge.svg)](https://github.com/lgcorzo/sha256-simd/actions)
[![Go Report Card](https://goreportcard.com/badge/github.com/lgcorzo/sha256-simd)](https://goreportcard.com/report/github.com/lgcorzo/sha256-simd)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

Accelerate SHA256 computations in pure Go using AVX-512, Intel SHA Extensions, and ARM64 Cryptography Extensions.
On AVX-512, it provides up to 8x improvement (over 3 GB/s per core).
SHA Extensions give a performance boost of close to 4x over native standard library implementations.

---

## Dark Gravity Factory & Sovereign Support

This repository is actively maintained under **@lgcorzo** as part of the **Sovereign MinIO & Dark Gravity Ecosystem**—a maintained sovereign storage and Dark Gravity repository ecosystem providing enterprise-grade object storage, SIMD-accelerated computing, and cryptographic infrastructure.

### Rationale & Strategic Importance

* **Full Supply-Chain Autonomy:** Eliminates external dependencies and safeguards against upstream license changes, unexpected deprecations, or sudden breaking modifications.
* **Dark Gravity Factory Core Integration:** Powers high-throughput hash verification, payload integrity checks, and data pipeline security for autonomous AI processing and automated agent infrastructure.
* **Auditability & Security Maintenance:** Continuous automated vulnerability analysis and security patching designed to facilitate auditing and traceability.
* **Ecosystem Interoperability:** Engineered for seamless integration across all 38 repositories in the @lgcorzo ecosystem (MinIO Server, KES, MC, Operator, DirectPV, Console, and SIMD hardware acceleration libraries).

### Automated CI/CD Maintenance Architecture

```
                       ┌──────────────────────────────────────────┐
                       │   Dark Gravity Autonomous AI Factory    │
                       └────────────────────┬─────────────────────┘
                                            │
                          ┌─────────────────┴─────────────────┐
                          ▼                                   ▼
              ┌───────────────────────┐           ┌───────────────────────┐
              │ Sovereign Repositories│           │ Continuous Security & │
              │   (@lgcorzo / 38)     │           │ Automated CI/CD Matrix│
              └───────────┬───────────┘           └───────────┬───────────┘
                          │                                   │
                          └─────────────────┬─────────────────┘
                                            ▼
                       ┌──────────────────────────────────────────┐
                       │  Zero-CVE Compliance & AI Operations    │
                       └──────────────────────────────────────────┘
```

---

<!--DG:ECOSYSTEM-POINTER-->
## Dark Gravity & Sovereign Storage Ecosystem

This repository is an actively maintained component of the **@lgcorzo Sovereign Storage & Dark Gravity Portfolio** (`63` public repositories: `61` active + `2` archived; `22` non-fork + `41` forks, with `lgcorzo/kes` archived `FROZEN_READONLY`).

Rather than duplicating the full multi-repository catalog inside each fork, the canonical, CI-verified repository map and fork governance policy are maintained in one place:
- **Canonical Repository Map**: <https://lgcorzo.github.io/REPOSITORIES.md>
- **Fork Governance & Policy**: <https://lgcorzo.github.io/fork-policy.html>
- **Unified Ecosystem Portal**: <https://lgcorzo.github.io/start-here/>
<!--/DG:ECOSYSTEM-POINTER-->

---

## Introduction

This package is designed as a drop-in acceleration replacement for `crypto/sha256`.
For ARM CPUs with Cryptography Extensions, SHA2 instructions provide massive speedups. For x86 CPUs, AVX-512 and Intel SHA Extensions deliver up to 8x speedup over standard algorithms.

This package uses Go assembly.
The AVX-512 implementation is based on Intel's "multi-buffer crypto library for IPSec", while other x86 implementations follow "Fast SHA-256 Implementations on Intel Architecture Processors" by J. Guilford et al.

## Support for Intel SHA Extensions

Support for Intel SHA Extensions offers a significant performance boost on supported hardware (e.g., Intel Celeron J3455, AMD Ryzen):

```
$ benchcmp avx2.txt sha-ext.txt
benchmark           AVX2 MB/s    SHA Ext MB/s  speedup
BenchmarkHash5M     514.40       1975.17       3.84x
```

Optimized padding and endian conversions further speed up all implementations for small and large inputs.

## Support for AVX-512

AVX-512 results in up to 8x performance improvement over AVX2 (3.0 GHz Xeon Platinum 8124M CPU):

```
$ benchcmp avx2.txt avx512.txt
benchmark           AVX2 MB/s    AVX512 MB/s  speedup
BenchmarkHash5M     448.62       3498.20      7.80x
```

The AVX-512 implementation processes 16 checksums in parallel across ZMM registers. One or more AVX-512 processing servers ([`Avx512Server`](https://github.com/lgcorzo/sha256-simd/blob/master/sha256blockAvx512_amd64.go#L294)) can be instantiated to hash over 3 GB/s per core:

```go
import "github.com/lgcorzo/sha256-simd"

func main() {
	server := sha256.NewAvx512Server()
	h512 := sha256.NewAvx512(server)
	h512.Write(fileBlock)
	digest := h512.Sum([]byte{})
}
```

## Drop-In Replacement

Use `github.com/lgcorzo/sha256-simd` as a standard hash writer:

```go
import "github.com/lgcorzo/sha256-simd"

func main() {
	shaWriter := sha256.New()
	io.Copy(shaWriter, file)
}
```

## Performance

Single-core performance for inputs > 1 MB:

| Processor                         | SIMD    | Speed (MB/s) |
| :-------------------------------- | :------ | -----------: |
| 3.0 GHz Intel Xeon Platinum 8124M | AVX-512 |         3498 |
| 3.7 GHz AMD Ryzen 7 2700X         | SHA Ext |         1979 |
| 1.2 GHz ARM Cortex-A53            | ARM64   |          638 |

## Tooling (asm2plan9s)

To assemble SIMD instructions into Go assembly BYTE sequences, see [`lgcorzo/asm2plan9s`](https://github.com/lgcorzo/asm2plan9s).

## ARM SHA Extensions

ARMv8 Cryptography Extensions accelerate SHA256 computations on ARM platforms:

```
minio@minio-arm:$ benchcmp golang.txt arm64.txt
benchmark                 golang         arm64        speedup
BenchmarkHash8Bytes-4     0.68 MB/s      5.70 MB/s      8.38x
BenchmarkHash1K-4         5.65 MB/s    326.30 MB/s     57.75x
BenchmarkHash8K-4         6.00 MB/s    570.63 MB/s     95.11x
BenchmarkHash1M-4         6.05 MB/s    638.23 MB/s    105.49x
```

## License

Released under the Apache License v2.0. See [LICENSE](LICENSE) for details.

---

### Fork Maintenance & Agent Transparency

- **Changes vs. Upstream:** Security dependency updates, CI/CD workflow fixes, and CodeQL remediation are tracked in the [commit history](https://github.com/lgcorzo/sha256-simd/commits) and [Pull Requests](https://github.com/lgcorzo/sha256-simd/pulls?q=is%3Apr).
- **Agent Tagging (`[agent]`):** Commits and pull requests generated automatically by agents in the Dark Gravity pipeline are prefixed with `[agent]` to distinguish automated maintenance from manual work.
