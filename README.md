# wasmparser

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/wasmparser/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/wasmparser/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/wasmparser@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/wasmparser/](https://blood-libs.github.io/wasmparser/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.498 ms | 0.712 ms | **Blood 1.43× faster** |
| WASM32 `Oz` gz | 39.8 KiB | 102.5 KiB | -61% |
| Native ELF / RSS | 289.8 KiB / 2368 KiB | 674.7 KiB / 2648 KiB | -57% ELF |
| LLVM Tests | 29/29 passed (1.33s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A pure-Blood (`v0.0.26`) **WebAssembly 2.0 binary parser, streaming section reader, operand-stack module validator, WAT disassembler, and binary module inspector** — inspired by [`bytecodealliance/wasm-tools`](https://github.com/bytecodealliance/wasm-tools) (`crates/wasmparser`).

- **Pure & freestanding (`caps: []`, `0 unsafe`, zero external dependencies, zero I/O):** compiles and runs identically on native targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` — a WebAssembly parser & validator that runs inside WebAssembly itself.
- **Zero-copy `BinaryReader` over `[u8]`:** bounds-checked fixed-width little-endian readers (`u8`, `u32`, `u64`, `f32`, `f64`, lossless `Ieee32`/`Ieee64` NaN bit patterns, `V128`), strict WebAssembly LEB128 (`var_u32`, `var_u64`, `var_i32`, `var_i64`, `var_i33`/`s33`) rejecting overlong encodings and non-canonical unused high bits, and strict UTF-8 string decoding.
- **Streaming `Parser` & Complete `Module` Model:** validates the `\0asm` magic header, version `1`, canonical section order (`1..9`, `12 DataCount`, `10 Code`, `11 Data`, with `0 Custom` allowed anywhere), and all 13 WebAssembly 2.0 sections — including full decoders for the **`name`** (subsections `0..=9`) and **`producers`** custom sections.
- **Full WebAssembly 2.0 Operator Set:** Core 1.0 control, parametric, variable, memory, and numeric ALU/conversion instructions + Multi-value blocks + Reference Types (`0xD0..0xD2`, `table.get/set`, `typed select`) + Sign-Extension (`0xC0..0xC4`) + Prefixed `0xFC` (saturating float-to-int `0..7`, bulk memory `8..11`, bulk table `12..17`) + Prefixed `0xFD` (**complete SIMD128** `0x00..0xFF`: vector loads/stores, lane loads/stores, `v128.const`, `i8x16.shuffle`, lane extract/replace, splats, swizzle, bitselect, shifts, comparisons, integer/float arithmetic, widening/narrowing, and conversions).
- **Spec-Compliant `Validator`:** enforces index-space bounds, `Function`/`Code` and `DataCount`/`Data` consistency, `MemArg` natural alignment, global mutability, constant expressions, `start` signature (`[] -> []`), `ref.func` declaration rules, duplicate exports (HashDoS-safe via `std.SecureMap`), SIMD lane bounds, configurable `WasmFeatures` (`mvp`, `wasm2`, `all`), anti-DoS `WasmLimits`, and the official WebAssembly polymorphic operand-stack type-checker (`unreachable`, `br`, `br_table`, `return`).
- **WAT Disassembler & Module Audit (`ModuleSummary`):** renders readable, indented WebAssembly Text Format (`module_to_wat` / `wasm_to_wat`) built on `std.text.Builder` with resolved `name` section symbols, special IEEE-754 floats (`nan`, `nan:0x...`, `inf`, `-inf`, `-0.0`), and escaped data strings, plus `summarize_module` / `summarize_bytes` for auditing section counts, code vs. data footprint, SIMD/bulk-memory usage, and debug metadata.

## Installation

Add `wasmparser` to your Blood package:

```sh
blood pkg add github:Blood-Libs/wasmparser@v0.2.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "wasmparser"
            source: .Git { url: "https://github.com/Blood-Libs/wasmparser.git", tag: "v0.2.0" }
        }
    ]
}
```

## Quick Start

### Parse a Module (`parse_module` & Streaming `Parser`)

```blood
// Full module AST (automatically decodes `name` and `producers` custom sections)
let module: wasmparser.Module = wasmparser.parse_module(wasm_bytes)?
let func_count: u64 = module.functions.len()

// Or stream section-by-section with zero-copy slicing:
let parser: wasmparser.Parser = wasmparser.Parser.new(wasm_bytes)
while true {
    let .Some(payload) = parser.next()? else { break }
    match move payload {
        .Version { version, .. } => {
            // version == 1
        }
        .ExportSection(exports) => {
            // inspect exports
        }
        .CodeSection(bodies) => {
            // inspect decoded Operator streams
        }
        .End(_) => break,
        _ => {}
    }
}
```

### Validate a Module (`Validator.validate`)

```blood
// Default WebAssembly 2.0 validation (full polymorphic stack type-checking)
let validator: wasmparser.Validator = wasmparser.Validator.new()
let valid_module: wasmparser.Module = validator.validate(wasm_bytes)?

// Strict MVP-only validation, or enable memory64 + multi-memory + shared memory:
let mvp_validator: wasmparser.Validator = wasmparser.Validator.with_features(wasmparser.WasmFeatures.mvp())
let extended_validator: wasmparser.Validator = wasmparser.Validator.with_features(wasmparser.WasmFeatures.all())

// Anti-DoS custom limits for untrusted inputs:
let tight_limits: wasmparser.WasmLimits = wasmparser.WasmLimits {
    max_functions: 10_000u32,
    max_function_size: 1_048_576u32,
    max_control_depth: 128u32,
}
let bounded: wasmparser.Validator = wasmparser.Validator.with_limits(tight_limits)
let checked: wasmparser.Module = bounded.validate(untrusted_bytes)?
```

### Disassemble to WAT (`module_to_wat` / `wasm_to_wat`)

```blood
let wat: str = wasmparser.wasm_to_wat(wasm_bytes)?
// (module $math_mod
//   (type (;0;) (func (param i32 i32) (result i32)))
//   (func $add (type 0) (param $x i32) (param $y i32) (result i32)
//     local.get 0
//     local.get 1
//     i32.add
//   )
//   (export "add" (func 0))
// )
```

### Audit & Inspect a Binary (`ModuleSummary`)

```blood
let summary: wasmparser.ModuleSummary = wasmparser.summarize_bytes(wasm_bytes)?
// summary.section_count, summary.import_count, summary.defined_func_count,
// summary.export_count, summary.total_instructions, summary.total_code_bytes,
// summary.total_data_bytes, summary.total_custom_bytes,
// summary.has_name_section, summary.has_producers_section,
// summary.uses_simd, summary.uses_bulk_memory
```

## WebAssembly 2.0 Parity Matrix

| Feature / Proposal | Binary Parsing | Validation | WAT Disassembly | Notes |
|---|:---:|:---:|:---:|---|
| Core WebAssembly 1.0 MVP (all 12 MVP sections) | Full | Full | Full | Strict LEB128, UTF-8, section order, polymorphic stack |
| Multi-value (functions & indexed block types) | Full | Full | Full | Full `s33` blocktype & multi-result stacks |
| Mutable Globals (import & export) | Full | Full | Full | Gated by `WasmFeatures.mutable_global` |
| Sign-Extension Operators (`0xC0..0xC4`) | Full | Full | Full | All 5 ops |
| Non-trapping Float-to-Int (`0xFC 0x00..0x07`) | Full | Full | Full | All 8 saturating trunc ops |
| Bulk Memory & `DataCount` (`id = 12`, `0xFC 0x08..0x11`) | Full | Full | Full | Passive/active data & elem, `DataCount` before `Code` |
| Reference Types (`funcref`, `externref`, `0xD0..0xD2`, `table.*`) | Full | Full | Full | Multi-table, `typed select`, `ref.func` declaration check |
| SIMD128 (`v128`, `0xFD 0x00..0xFF`) | Full | Full | Full | Complete 236-op WASM 2.0 SIMD128 set + lane bounds |
| Custom Sections (`name` 0..9, `producers`) | Full | Strict decoders | Full (`name` symbols) | Malformed custom sections ignored in module load per spec |
| Memory64 / Multi-Memory / Shared Memory limits | Full | Opt-in (`WasmFeatures.all()`) | Full | Disabled by default in `WasmFeatures.wasm2()` |
| Component Model / WasmGC (`0xFB`) / Exceptions / Threads Atomics (`0xFE`) / Relaxed SIMD (`0xFD 0x100+`) | Not yet | Not yet | Not yet | Out of WebAssembly 2.0 core scope (future phase) |

## Known Limitations

- **Post-2.0 proposals:** WebAssembly Component Model, WasmGC (`0xFB` prefix, `rec` groups, `struct`/`array` types), Exception Handling (`tag` section `13`, `try_table`), Tail Calls (`return_call`), Extended Constant Expressions (`i32.add` in const-expr), Atomic instructions (`0xFE` prefix), and Relaxed SIMD (`0xFD 0x100..0x113`) are not implemented in `v0.1.0` and are rejected cleanly with `WasmError`.
- **Single-buffer streaming:** `Parser` streams sections incrementally over a complete `[u8]` slice (`Parser.next`) without allocating intermediate buffers for unread sections, rather than buffering partial chunked network reads across calls.
- **WAT formatting:** emits flat (unfolded) stack-machine WAT syntax with resolved `name` section identifiers; it does not include a WAT-to-WASM text parser (`wat2wasm`).

## Verification

```sh
blood check
blood test --engine vm
blood test --engine native
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bytecodealliance/wasm-tools` (`wasmparser` 0.246.x) using identical fixtures, identical FNV-1a 64-bit output checksums (`12759041627981841193`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse and fully validate 24 V8-verified WebAssembly 2.0 binary modules (215 KiB, 735 defined functions, 102,036 decoded instructions across all Wasm 2.0 sections) and fold section/export/operator counts into FNV-1a.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.498 ms/call | 0.712 ms/call | **Blood 1.43× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2368 KiB | 2648 KiB | -11% |
| **Native ELF binary** (stripped release) | 289.8 KiB | 674.7 KiB | -57% |
| **Release build time** (cold) | 2.4s | 12.4s | 5.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.906 ms/call | 1.416 ms/call | **Blood 1.56× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 198.3 KiB / **53.1 KiB** | 420.1 KiB / 119.8 KiB | -56% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 109.9 KiB / **39.8 KiB** | 295.7 KiB / 102.5 KiB | -61% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (1.33s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, fusing binary decode + operand-stack validation into a single pass with a 128-byte inline operand stack, 16-byte `Copy` control frames, and opcode LUTs achieved a **3.07× speedup** (`1.53 ms` → `0.498 ms`, **~432 MB/s** with `0 unsafe`!), beating Bytecode Alliance's `wasmparser` by **1.43× natively** and **1.56× in WASM32**, with -57% ELF, -61% `Oz` gzipped WASM (`39.8 KiB`), and -11% RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
See [`NOTICE.md`](NOTICE.md) for upstream attribution to `bytecodealliance/wasm-tools` (`crates/wasmparser`) and the W3C WebAssembly 2.0 Specification.
