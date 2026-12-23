# secure-core-multiplatform

纯 Lin 一码四端统一安全业务核心样板工程：串联国密（`gm`）、后量子密码（`pqc`）、本地加密 KV（`kv`）、精确十进制金融账本（`decimal`）、RFC 6455 WebSocket 二进制安全信封（`ws`）以及多端桥接校验（`bridge-core`）。

> **一份纯 Lin 安全业务核心，面向 Android、iOS、鸿蒙（OpenHarmony）与 WASM32 四端复用。**
>
> 已在隔离官方工具链 **Lin `0.20.2`（`aarch64-macos`）** 下验证，全部依赖均来自官方索引 `https://linlang-dev.github.io/packages`（零 `path` 依赖）。

[English](README.md) | [简体中文](README.zh-CN.md)

## 合规与安全免责声明

- **未获商密认证（OSCCA）**：本仓库为开源样板与参考集成，**未经第三方安全审计，亦未获得国家密码管理局商用密码认证（OSCCA / 商密检测）**；严禁直接替代持证密码模块或 HSM 用于法定密评生产场景。
- **高级 GC 语言运行时限制**：纯 Lin 实现，不提供汇编级恒定时间保证、`mlock` 安全内存或不可消除的堆内存清零保证。
- **确定性 KAT 辅助函数**：`*WithK`、`*Internal`、`*Deterministic`、`PutWithNonce` 仅用于确定性已知答案测试（KAT）；生产调用必须使用基于 `std.rand` 的随机化入口。

## 架构与模块

| 模块 | 依赖 | 职责 |
| :--- | :--- | :--- |
| `src/types.lin` | 仅 std | `CoreErrorKind`、`CoreError`、`CoreLimits`、`SecuritySuite`、`SealedPayload`、`SecureEnvelope`、`LedgerEntry`、`LedgerSummary`、`TargetSpec`、`BridgeAuditReport` |
| `src/core.lin` | `gm`、`pqc`、`ws`、`std.rand` | SM3 / HMAC-SM3 / HKDF-SM3、SM4-GCM（RFC 8998）、SM2 DER 签验与 `C1C3C2` 加解密、ML-KEM-768、ML-DSA-65、域分离混合会话密钥派生（`SCMP-HYBRID-V1`）、严格 `SCMP` 二进制信封编解码与 RFC 6455 二进制帧封装 |
| `src/ledger.lin` | `decimal` | `DecimalLedger`：精确十进制转账、`HalfEven` 银行家舍入手续费与余额守恒校验（`sum(accounts) + feePool == genesisTotal`） |
| `src/vault.lin` | `kv`、`gm`、`std.rand` | `EncryptedVault`（`@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_THREADS)`）：SM4-GCM 加密本地 KV，HKDF-SM3 派生子密钥并绑定记录级 AAD（`SCMP-KV-V1:<keyId>:<key>`） |
| `src/bridge_schema.lin` | `bridge_core`（`lin-community/bridge-core`） | 规范 `@ReprC` / `@Serialize` / `@Export` ABI 描述符、四端目标清单，以及 `BridgeProfile.Android()`（`SEM042`）与 `BridgeProfile.Ios()`（`SEM043`）双重校验 |

`lin.toml` 全部使用官方索引版本（`lin.lock` **零 `path` 依赖**）：
- `lin-community/gm 0.1.7`
- `lin-community/pqc 0.1.2`
- `lin-community/kv 0.1.0`
- `lin-community/decimal 0.1.0`
- `lin-community/ws 0.3.1`
- `bridge_core` -> `lin-community/bridge-core 0.1.0`（C16 别名）
- 传递依赖：`crypto 0.1.8`、`hmac 0.1.5`、`tls 0.2.1`

## 四端构建与验证矩阵（`aarch64-macos` 实测）

工具链：`LIN_HOME=.../lin/.lin/toolchains/0.20.2`（`lin 0.20.2`）：

| 目标平台 | 构建命令 | 状态 | 产物体检 | SDK / 运行时说明 |
| :--- | :--- | :--- | :--- | :--- |
| **`aarch64-macos`（本机）** | `lin test --no-cache -v .` / `--race -v .` | **通过** | 11/11（`7.91s`），`--race` 11/11（`13.93s`） | 已完成本机全量运行验证 |
| **`aarch64-android`** | `lin build . --target aarch64-android --shared -o libscmp_android.so` | **已产出（原生代码生成）** | `357K`，`ELF64 AArch64 DYN`，全部 4 个 `LOAD` 段 **`Align 0x4000`（16 KiB 对齐）**，`NEEDED: [libc.so]`，**0 个未解析 `__errno_location`** | 使用本机 NDK `28.2.13676358` 工具做 ELF 检查；未在真机/模拟器运行 |
| **`aarch64-ios`** | `lin build . --target aarch64-ios --static -o libscmp_ios.a` | **已产出（原生代码生成）** | `341K`，`ar` 静态库（`__.SYMDEF` + `lin_mod.o`，`MH_MAGIC_64 ARM64 OBJECT`） | **本机未安装 Xcode `iphoneos` SDK**；未做 `.framework`/App 链接与真机运行 |
| **`aarch64-ohos`** | `lin build . --target aarch64-ohos --shared -o libscmp_ohos.so` | **已产出（原生代码生成）** | `333K`，`ELF64 AArch64 DYN`，`LOAD` 段 `Align 0x1000`，0 个未解析 `__errno_location` | **本机未安装 DevEco / OHOS SDK**；未做 NAPI/HAP 链接与真机运行 |
| **`wasm32-wasi`** | `lin build . --target wasm32-wasi -o scmp.wasm` | **上游阻塞** | 退出码 1，唯一上游报错：`.lin/deps/ws/src/handshake.lin: error[SEM065]: module "std.http" is unavailable on target wasm32-wasi (requires: BuildTarget.HAS_NET)` | `ws@0.3.1` 无条件导入 `std.http`；`kv@0.1.0` 仅门控 `HAS_FS` 但内部使用 `Channel[Bool]`（`HAS_THREADS`），故本仓库 `src/vault.lin` 显式门控为 `HAS_FS && HAS_THREADS`。本仓库 `src/` 自身在 `wasm32-wasi` 下 **0** 条 `SEM065` 报错 |

> **导出符号说明**：本样板将 `@Export` ABI 面以描述符字符串（`CORE_BRIDGE_SCHEMA_SRC`）交由 `bridge-core` 校验，未在 `src/` 内直接编写 `pub fun Main()` 或手写 C ABI 胶水；实际业务工程通过 `android-bridge`、`ios-bridge`、`ohos-bridge` 生成 JNI/Kotlin、Swift 与 NAPI/ArkTS 绑定层。

## 本机测试覆盖

- **GM/T 0004-2012 SM3**：`"abc"` 标准摘要向量、HMAC-SM3 校验与篡改拒收、HKDF-SM3 确定性与长度校验。
- **RFC 8998 Appendix A.1 SM4-GCM**：标准密文+标签向量、密文/AAD 篡改拒收、CSPRNG nonce 封装、密钥/nonce 长度校验。
- **GB/T 32918.5-2017 / GM/T 0003.5 SM2**：公钥编码向量、确定性 `SignWithK` 原始/DER 往返与篡改拒收、`C1C3C2` 加解密与 C3 篡改拒收。
- **NIST FIPS 203 ML-KEM-768**：`ek`/`dk`/`ct` SHA3-256 向量、共享密钥向量、隐式拒绝向量与混合会话密钥分歧校验。
- **NIST FIPS 204 ML-DSA-65**：`pk`/`sig` SHA3-256 向量、验签与错误域上下文拒收。
- **精确十进制账本**：`0.1 + 0.2 == 0.3`、`HalfEven` 舍入（`0.025 -> 0.02`、`0.075 -> 0.08`）、余额守恒不变量、自转/余额不足/负数/`NaN` 拦截。
- **安全信封与 WS 帧封装**：`SCMP` 二进制信封 + RFC 6455 二进制帧往返；拒收坏 magic、版本、套件 ID、截断、尾随字节、超限 AAD 与 WS 尾随字节。
- **加密本地 KV**：CRUD、压缩与重开恢复、**AAD 键绑定防移植测试**（将 `token:a` 的原始密文复制到 `token:swapped` 必须验签失败）、错误主密钥拒收与键值边界校验。
- **`bridge-core` 校验**：Android 与 iOS 双重 profile 0 报错（2 结构体、1 枚举、6 导出函数）；负向测试验证 `@ReprC` 内含 `String` 分别触发 `SEM042`（Android）与 `SEM043`（iOS）。
- **并发与竞态（`--race`）**：4 协程并发执行 SM3/SM4/WS 信封往返 + 4 协程并发读写 `EncryptedVault`（共 60 条活键核验）。

## 已知限制

- `wasm32-wasi` 整包构建受上游 `ws@0.3.1` 阻塞（`handshake.lin` 无条件导入需要 `BuildTarget.HAS_NET` 的 `std.http`）。
- `EncryptedVault` 要求 `BuildTarget.HAS_FS && BuildTarget.HAS_THREADS`（`kv@0.1.0` 内部使用 `Channel[Bool]` 加锁）。
- `aarch64-android` / `aarch64-ios` / `aarch64-ohos` 产物由 Lin `0.20.2` 原生后端生成，本机尚未执行对应平台 App 链接与真机测试。
- `src/` 仅暴露纯 Lin 库 API，不含 `pub fun Main()` 或手写 C ABI 胶水。

## 本地验证命令

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
