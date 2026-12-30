# Changelog

All notable changes to `wasmparser` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance

Major fused single-pass decode+validate, register-hoisted opcode loop, inline operand stack, and fast LEB128 optimization pass preserving 100% public API compatibility, `caps: []`, and `0 unsafe`:

- **Fused single-pass `Validator.validate(bytes)` (`validator.blood`):**
  - Replaced the two-pass `parse_module` + `validate_module` pipeline in `Validator.validate(bytes)` with a single fused pass (`decode_and_validate_body_ops`) that decodes and validates every WebAssembly section and function body simultaneously, eliminating the second full pass over decoded `Operator` streams while returning the exact same complete `Module`.
  - Hoisted the bytecode cursor (`data`, `data_len`, `pos`), read-only `locals: [u8]` view, `ctrl_depth`, `cur_height`, and `sp` into loop-local registers, avoiding repeated struct/slice loads across hot instruction loops.
  - Replaced per-function heap `Vec<ValType>` operand stacks and heap-owning control frames with a reusable per-module `FastFuncVal` featuring a 128-byte inline stack array (`stk: [u8; 128]`) with seamless overflow (`overflow: Vec<u8>`) for deep stacks (`> 128`), compact 1-byte `VT_*` operand tags, and `@derive(Copy)` 16-byte `CompactFrame` entries (zero per-instruction and zero per-frame heap allocations).
  - Added a 128-byte `SIMPLE_OP_SIG_LUT` covering all zero-immediate numeric/ALU/comparison/conversion opcodes (`0x45..=0xC4`) and a 23-byte `MEM_OP_META_LUT` covering all linear memory loads and stores (`0x28..=0x3E`).
  - Added zero-call inline fast paths in the fused loop for the hottest WebAssembly instructions: 1-byte `local.get`/`local.set`/`local.tee`, 1-byte and 2-byte signed LEB128 `i32.const`, 1-byte `i64.const`, direct `load_u32_le`/`load_u64_le` `f32.const`/`f64.const`, 2-byte single-memory32 `MemArg` loads/stores, `0x45..=0xBF` LUT ALU ops, inline `select`/`drop`, 1-byte `block`/`loop`/`if`/`br`/`br_if`/`call`/`global.get`/`global.set`, and `0xFC` saturating float-to-int (`0x00..=0x07`).
  - Eliminated `m.types.clone()`, added zero-allocation constant expression validation (`validate_const_expr`), and added a zero-allocation linear duplicate export check for `<= 32` exports (retaining `SecureMap` for `> 32`).
  - Rewrote `Validator.validate_module(m)` to use the same zero-clone `FastFuncVal` and `CompactFrame` engine.
- **Fast LEB128, fixed-width loads, and ASCII strings (`reader.blood`, `error.blood`):**
  - Added `@inline` single-byte LEB128 fast paths (`b < 0x80`) with `@cold` out-of-line multi-byte helpers for `read_var_u32`, `read_var_u64`, `read_var_i32`, `read_var_i64`, and `read_var_i33`.
  - Marked hot reader primitives (`read_u8`, `peek_u8`, `read_bytes`, `sub_reader`, `read_val_type`, `read_ref_type`, `read_block_type`) `@inline`, used `std.bytes.load_u32_le` / `load_u64_le` for little-endian integer and IEEE float reads, added an inline ASCII fast path via `std.bytes.to_str_ascii` in `read_str_limited`, and marked `WasmError.new` `@cold`.
- **Streamlined operator decoder & tight pre-sizing (`operator.blood`):**
  - Tightened `Vec<Operator>` pre-sizing to `((rem * 5) >> 3) + 8` in both `decode_function_operators` and `decode_and_validate_body_ops` (eliminating reallocations while cutting over-allocation by ~35%).
  - Added 2-byte inline `read_memarg` fast path + `@cold read_memarg_slow`, pure tag-table `decode_simple_unit_op` (removing 128 duplicate arms from `OperatorReader.read`), and zero-`OperatorReader`-allocation `read_expr_operators` fast path for flat constant expressions.

### Tests

- Added `perf_fastpath_tests.blood` (+5 test suites, 29/29 total passing): fused vs split `Module` parity across 1-byte/2-byte/multi-byte LEB128, multi-value blocks, `br_table`, all 8 `0xFC` saturating truncations, deep operand stack spill & unwind across the 128-byte inline stack boundary (`sp = 140`), `<= 32` linear vs `> 32` `SecureMap` export deduplication, exact error-kind parity on invalid binaries, and a formal `@budget(max_heap_allocs: 10)` regression test proving zero per-op and zero per-frame allocations in `Validator.validate_module`.

## [0.1.0] - 2026-12-29

- Initial pure-Blood (`caps: []`, `0 unsafe`) WebAssembly 2.0 binary parser, streaming section reader, operand-stack module validator, WAT disassembler, and module inspector (Core + Multi-value + Bulk Memory + Sign-Extension + Non-trapping Float-to-Int + Reference Types + Mutable Globals + SIMD128 + `name`/`producers` custom sections).
