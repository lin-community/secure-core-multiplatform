# secure-core-multiplatform

Pure-Lin unified security core showcase combining Chinese National Cryptography (`gm`), NIST post-quantum cryptography (`pqc`), encrypted persistent local storage (`kv`), exact base-10 financial ledger (`decimal`), RFC 6455 binary envelope framing (`ws`), and multiplatform ABI schema validation (`bridge-core`).

> **One pure-Lin security core targeting Android, iOS, HarmonyOS (OpenHarmony), and WASM32.**
>
> Tested with isolated official **Lin `0.20.2` (`aarch64-macos`)** and pure registry dependencies from `https://linlang-dev.github.io/packages`.

[English](README.md) | [简体中文](README.zh-CN.md)

## Compliance & Security Disclaimer

- **Not OSCCA-certified**: This repository is an open-source showcase and reference integration that has **not** undergone third-party security audit or **OSCCA commercial cryptography certification (国家密码管理局商用密码认证 / 商密检测)**. Do **not** deploy it directly as a replacement for certified cryptographic modules or HSMs in regulated production environments.
- **High-level GC runtime**: Implemented in pure Lin without assembly-level constant-time guarantees, `mlock`, or guaranteed non-elidable heap wiping.
- **Deterministic KAT helpers**: `*WithK`, `*Internal`, `*Deterministic`, and `PutWithNonce` exist strictly for Known-Answer Testing (KAT). Production callers must use the randomized entry points backed by `std.rand`.

## Architecture

| Module | Dependencies | Responsibility |
| :--- | :--- | :--- |
| `src/types.lin` | std only | `CoreErrorKind`, `CoreError`, `CoreLimits`, `SecuritySuite`, `SealedPayload`, `SecureEnvelope`, `LedgerEntry`, `LedgerSummary`, `TargetSpec`, `BridgeAuditReport` |
| `src/core.lin` | `gm`, `pqc`, `ws`, `std.rand` | SM3 / HMAC-SM3 / HKDF-SM3, SM4-GCM (RFC 8998), SM2 DER sign/verify & `C1C3C2` encrypt/decrypt, ML-KEM-768, ML-DSA-65, domain-separated hybrid session key derivation (`SCMP-HYBRID-V1`), strict `SCMP` binary envelope codec, and RFC 6455 binary WebSocket framing |
| `src/ledger.lin` | `decimal` | `DecimalLedger`: exact base-10 transfers, `HalfEven` banker's rounding fees, and exact conservation check (`sum(accounts) + feePool == genesisTotal`) |
| `src/vault.lin` | `kv`, `gm`, `std.rand` | `EncryptedVault` (`@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_THREADS)`): SM4-GCM encrypted local KV with HKDF-SM3 subkey derivation and record-scoped AAD (`SCMP-KV-V1:<keyId>:<key>`) |
| `src/bridge_schema.lin` | `bridge_core` (`lin-community/bridge-core`) | Canonical `@ReprC` / `@Serialize` / `@Export` ABI schema descriptor, 4-target manifest, and validation under both `BridgeProfile.Android()` (`SEM042`) and `BridgeProfile.Ios()` (`SEM043`) |

All dependencies in `lin.toml` are pure registry packages (`lin.lock` contains **zero** `path` dependencies):
- `lin-community/gm 0.1.7`
- `lin-community/pqc 0.1.2`
- `lin-community/kv 0.1.0`
- `lin-community/decimal 0.1.0`
- `lin-community/ws 0.3.1`
- `bridge_core` -> `lin-community/bridge-core 0.1.0` (C16 alias)
- Transitive: `crypto 0.1.8`, `hmac 0.1.5`, `tls 0.2.1`

## Per-Target Build Matrix (Honest Verification on `aarch64-macos`)

Tested with `LIN_HOME=.../lin/.lin/toolchains/0.20.2` (`lin 0.20.2`):

| Target | Command | Build Status | Artifact Inspection | External SDK / Runtime Caveat |
| :--- | :--- | :--- | :--- | :--- |
| **`aarch64-macos` (Host)** | `lin test --no-cache -v .` / `--race -v .` | **PASS** | 11/11 tests (`7.91s`), 11/11 `--race` (`13.93s`) | Full host execution verified |
| **`aarch64-android`** | `lin build . --target aarch64-android --shared -o libscmp_android.so` | **BUILT (native emission)** | `357K`, `ELF64 AArch64 DYN`, all 4 `LOAD` segments **`Align 0x4000` (16 KiB)**, `NEEDED: [libc.so]`, **0 undefined `__errno_location`**, 0 defined C ABI exports (library descriptor only) | NDK `28.2.13676358` tools used for ELF inspection; no Android device/emulator runtime test executed |
| **`aarch64-ios`** | `lin build . --target aarch64-ios --static -o libscmp_ios.a` | **BUILT (native emission)** | `341K`, `ar` archive (`__.SYMDEF` + `lin_mod.o`, `MH_MAGIC_64 ARM64 OBJECT`) | **Xcode `iphoneos` SDK is NOT installed** on this host; no `.framework` / iOS app linking or device run executed |
| **`aarch64-ohos`** | `lin build . --target aarch64-ohos --shared -o libscmp_ohos.so` | **BUILT (native emission)** | `333K`, `ELF64 AArch64 DYN`, `LOAD` segments `Align 0x1000`, 0 undefined `__errno_location` | **DevEco / OHOS SDK is NOT installed** on this host; no NAPI / HAP linking or device run executed |
| **`wasm32-wasi`** | `lin build . --target wasm32-wasi -o scmp.wasm` | **BLOCKED (upstream)** | Exit 1 with single upstream diagnostic: `.lin/deps/ws/src/handshake.lin: error[SEM065]: module "std.http" is unavailable on target wasm32-wasi (requires: BuildTarget.HAS_NET)` | `ws@0.3.1` unconditionally imports `std.http`; `kv@0.1.0` gates on `HAS_FS` only while using `Channel[Bool]` (`HAS_THREADS`), so this repo co-gates `src/vault.lin` on `HAS_FS && HAS_THREADS`. `src/` itself reports **0** `SEM065` errors on `wasm32-wasi` |

> **Honest note on `libscmp_android.so` / `libscmp_ohos.so` exports**: this showcase defines its `@Export` ABI surface as a validated schema string (`CORE_BRIDGE_SCHEMA_SRC`) checked by `bridge-core`, and does **not** emit live `@Export` C-ABI wrapper functions or `pub fun Main()` inside `src/`. Downstream apps generate JNI/Kotlin, Swift, or NAPI/ArkTS glue via `android-bridge`, `ios-bridge`, and `ohos-bridge`.

## Host Verification Coverage

- **GM/T 0004-2012 SM3**: exact `"abc"` digest vector, HMAC-SM3 verify/tamper, HKDF-SM3 determinism & length check.
- **RFC 8998 Appendix A.1 SM4-GCM**: exact ciphertext+tag vector, ciphertext/AAD tamper rejection, CSPRNG nonce helper, key/nonce length checks.
- **GB/T 32918.5-2017 / GM/T 0003.5 SM2**: exact public key encoding, deterministic `SignWithK` raw/DER vector, verify/tamper rejection, `C1C3C2` encrypt/decrypt round-trip & C3 tamper rejection.
- **NIST FIPS 203 ML-KEM-768**: exact SHA3-256 of `ek`/`dk`/`ct`, shared secret vector, implicit rejection vector, and `DeriveHybridSessionKey` divergence check.
- **NIST FIPS 204 ML-DSA-65**: exact SHA3-256 of `pk`/`sig`, verify, and wrong-context rejection.
- **Exact Decimal Ledger**: `0.1 + 0.2 == 0.3`, `HalfEven` fee rounding (`0.025 -> 0.02`, `0.075 -> 0.08`), exact conservation invariant, self-transfer/insufficient/negative/`NaN` guards.
- **Secure Envelope & WS Framing**: `SCMP` binary envelope + RFC 6455 binary frame round-trip; rejects bad magic, version, suite id, truncation, trailing bytes, oversized AAD, and trailing WS bytes.
- **Encrypted Local KV Vault**: CRUD, compaction + reopen recovery, **AAD key-binding tamper check** (copying raw ciphertext from `token:a` to `token:swapped` fails authentication), wrong master key rejection, key/value bounds checks.
- **`bridge-core` Schema Validation**: both `BridgeProfile.Android()` and `BridgeProfile.Ios()` pass with 0 errors (2 structs, 1 enum, 6 exported functions); negative test confirms non-FFI-safe `String` inside `@ReprC` fails with `SEM042` (Android) and `SEM043` (iOS).
- **Concurrency (`--race`)**: 4 coroutines running concurrent SM3/SM4/WS envelope loops + 4 coroutines running concurrent `EncryptedVault` put/get operations (60 live keys verified).

## Known Limitations

- `wasm32-wasi` package build is blocked upstream by `ws@0.3.1` (`handshake.lin` unconditionally imports `std.http`, requiring `BuildTarget.HAS_NET`).
- `EncryptedVault` requires `BuildTarget.HAS_FS && BuildTarget.HAS_THREADS` because `kv@0.1.0` uses `Channel[Bool]` internally for instance locking.
- `aarch64-android` / `aarch64-ios` / `aarch64-ohos` artifacts are natively emitted by Lin `0.20.2`, not yet linked/executed inside platform SDK apps on this host.
- `src/` exposes pure-Lin library APIs only (no `pub fun Main()`, no hand-written C-ABI glue).

## Quick Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
