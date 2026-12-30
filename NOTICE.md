# Third-Party Notices and Attribution

This package (`wasmparser`) is an independent, clean-room implementation of a
WebAssembly 2.0 binary parser, streaming section reader, operand-stack module validator,
WAT disassembler, and binary module inspector written in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native
targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `wasmparser` (in `bytecodealliance/wasm-tools`, `crates/wasmparser`)
- **Repository:** <https://github.com/bytecodealliance/wasm-tools>
- **Commit studied:** `484760a` (`484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`, 2026-12-29)
- **Original License:** Apache License 2.0 with LLVM Exception (`Apache-2.0 WITH LLVM-exception`) / Apache License 2.0 / MIT License
- **Original Copyright & Authors:** Copyright (c) Mozilla Foundation and Bytecode Alliance / The `wasm-tools` Contributors

The binary decoding rules (strict LEB128 bounds and sign-extension checks, `s33` block
types, `MemArg` flags, `Element` flags `0..=7`, `Data` flags `0..=2`, `name` and
`producers` custom sections, prefixed `0xFC`/`0xFD` opcode tables), default anti-DoS
engine limits (`WasmLimits`), and polymorphic operand-stack validation architecture were
studied from `bytecodealliance/wasm-tools/crates/wasmparser` and re-implemented
idiomatically in pure Blood with zero-copy `[u8]` slicing, `std.SecureMap` HashDoS
protection, and a `std.text.Builder` WAT disassembler.

## Specification Reference

- **Specification:** WebAssembly Core Specification, Version 2.0
  (<https://webassembly.github.io/spec/core/>)
- **Maintainer:** W3C WebAssembly Working Group & WebAssembly Community Group
