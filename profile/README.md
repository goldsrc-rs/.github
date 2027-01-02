# GoldSrc.rs Organization

<div align="center">

[![Rust: 2024 Edition](https://img.shields.io/badge/rust-2024_edition-orange.svg?logo=rust&logoColor=orange)](https://doc.rust-lang.org/edition-guide/rust-2024/)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license)
[![GitHub](https://img.shields.io/badge/github-goldsrc--rs-181717?logo=github)](https://github.com/goldsrc-rs)

**Next-generation, memory-safe Rust platform and WebAssembly plugin ecosystem for the GoldSrc engine.**  
*First-class specialization for Counter-Strike 1.6 (ReHLDS / ReGameDLL / Metamod / GoldClient).*

</div>

---

## Welcome to GoldSrc.rs

**GoldSrc.rs** is a modern, modular technology platform engineered to replace decades of legacy, unstable, and closed-source server modding tools (such as AMX Mod X / AMXX) with high-performance Rust, sandboxed WebAssembly (Wasmtime Component Model), and pure open-source engineering.

### Core Values & Philosophy

- **Zero-DRM & Zero-Snake-Oil**: Free as in freedom (MIT / Apache-2.0). No obfuscated binaries, no external billing check crashes, and no monopoly licensing lock-ins.
- **Microsecond Systems Craft**: Zero-allocation hot paths, cache-line alignment, and mechanical sympathy.
- **Memory Safety & Process Isolation**: Plugins run in isolated WebAssembly sandboxes. A plugin bug never crashes the dedicated server process.
- **Native UTF-8 Everywhere**: Seamless native internationalization without legacy CP1251 code page corruption.

---

## Ecosystem Repositories

> **How the layers fit together:** `goldsrc-engine` is our clean-room Rust engine, `goldsrc-hub` is the unified desktop launcher/hub (game manifests, profiles, CAS asset cache), and each game/mod lives in its own repository (starting with `goldsrc-cstrike` for Counter-Strike 1.6 client & server). The **Modding Platform** (`goldsrc`, `goldsrc-runtime`, `goldsrc-sdk`, `goldsrc-cli`, `goldsrc-plugins`) is **host-agnostic**: it runs on **both** legacy GoldSrc / ReHLDS / Metamod **and** our own `goldsrc-engine`.

| Pillar | Repository | Status | Description | Audience |
| :--- | :--- | :---: | :--- | :--- |
| **Engine** | [**`goldsrc-engine`**](https://github.com/goldsrc-rs/goldsrc-engine) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Engine**: clean-room, zero-Bevy, deterministic Rust 2024 engine, `pm_shared` physics, BSP30/MDL/WAD codecs, VFS, netcode, and `abi-barrier` C-ABI FFI. | Engine & Systems Developers |
| **Hub** | [**`goldsrc-hub`**](https://github.com/goldsrc-rs/goldsrc-hub) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Hub**: unified game launcher, mod/manifest manager (`goldhub-manifest`), and content-addressed asset cache for GoldSrc.rs games. | Players & Mod Managers |
| **Games** | [**`goldsrc-cstrike`**](https://github.com/goldsrc-rs/goldsrc-cstrike) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Counter-Strike 1.6**: clean-room CS 1.6 desktop client, authoritative server, additive HUD, and VGUI2 built on `goldsrc-engine`. | Players & Game Developers |
| **Modding** | [**`goldsrc`**](https://github.com/goldsrc-rs/goldsrc) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Modding Facade**: official meta-crate (`use goldsrc::prelude::*;`) and unified standards for legacy GoldSrc/ReHLDS and `goldsrc-engine`. | Plugin Authors & Integrators |
| **Modding** | [**`goldsrc-runtime`**](https://github.com/goldsrc-rs/goldsrc-runtime) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Modding Runtime**: Wasmtime Component Model host & hot-reload runtime for legacy GoldSrc/ReHLDS/Metamod and `goldsrc-engine`. | Server Administrators & DevOps |
| **Modding** | [**`goldsrc-sdk`**](https://github.com/goldsrc-rs/goldsrc-sdk) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Modding SDK**: pure guest SDK, procedural macros (`#[plugin]`, `#[command]`), SPI/WIT bindings, and mod adapters (`goldsrc-sdk-cstrike`). | Plugin & Game Mode Developers |
| **Modding** | [**`goldsrc-cli`**](https://github.com/goldsrc-rs/goldsrc-cli) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Modding CLI**: developer CLI (`grs`) for scaffolding, building, and packaging WASM plugins. | Plugin Developers |
| **Modding** | [**`goldsrc-plugins`**](https://github.com/goldsrc-rs/goldsrc-plugins) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Modding Plugins**: official suite of WASM plugins (`administration`, `chat_director`, `map_manager`, `menu_frontend`, `moderation`, `privileges`, `coreutils`). | Server Administrators |
| **Modding** | [**`goldsrc-template-plugin-rust`**](https://github.com/goldsrc-rs/goldsrc-template-plugin-rust) | ![Active](https://img.shields.io/badge/status-active-brightgreen) | **GoldSrc.rs — Modding Template**: starter repository for scaffolding new plugins with `cargo generate`. | Plugin Developers |

---

## Quickstart for Plugin Developers

Scaffold and compile your first GoldSrc WebAssembly plugin in seconds:

```bash
# 1. Install the GoldSrc Developer CLI
cargo install --git https://github.com/goldsrc-rs/goldsrc.git grs

# 2. Add the unified facade crate to your Cargo.toml
# [dependencies]
# goldsrc = { git = "https://github.com/goldsrc-rs/goldsrc.git", branch = "dev" }
```

```rust
use goldsrc::prelude::*;

#[plugin]
pub struct MyPlugin;

impl Plugin for MyPlugin {
    fn on_load(&mut self) -> Result<()> {
        log_info!("MyPlugin initialized on GoldSrc.rs!");
        Ok(())
    }
}
```

---

## Security & Execution Model

1. **WebAssembly Sandboxing (Tier-1)**: Plugins execute within memory-isolated WebAssembly components. Memory limits, CPU instructions, and capability permissions (`#[permissions]`) are strictly enforced by the host.
2. **Deterministic FFI & Crash Containment**: All C-ABI boundaries are wrapped with re-entrant panic barriers (`catch_unwind`), guaranteeing that engine callbacks never cause undefined behavior.
3. **Decoupled Architecture**: Plugins never touch raw server pointers directly; all interactions pass through typed WIT component interfaces.

---

## Getting Involved & Contributing

We welcome community contributions, suggestions, and benchmarks! Check out the [Contributing Guide](CONTRIBUTING.md) and join us in building the next generation of GoldSrc gaming.

---

## Trademark Notice

> [!NOTE]  
> Half-Life, GoldSrc, and Counter-Strike are trademarks and/or registered trademarks of Valve Corporation.  
> GoldSrc.rs is an independent, non-commercial open-source project and is not affiliated with, endorsed by, or sponsored by Valve Corporation or the Rust Foundation.

---

## License

All official GoldSrc.rs projects are dual-licensed under **MIT** OR **Apache-2.0**.
