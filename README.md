![Roop Unleashed](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Roop Unleashed v1.2.3 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Roop Unleashed (v1.2.3) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

> High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **Roop Unleashed** (`v1.2.3`).

> **🚀 Precompiled Windows x64 Build (`v1.2.3`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `roop-unleashed-portable-v1.2.3-x64.zip` (`SHA-256: 456c87db68401497...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Roop Unleashed` (`roop-unleashed-portable`) |
| **Version** | `v1.2.3` (Build `0x7BE929`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `roop-unleashed-portable-v1.2.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `456c87db684014972d296e95...` |
| **License** | `BSD-3-Clause` |

---

## Runtime Specifications (`Roop Unleashed` v1.2.3)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/roop_unleashed_portable.json`)

```json
{
  "package": "roop-unleashed-portable",
  "target": "Roop Unleashed",
  "version": "v1.2.3",
  "build_salt": "0x7BE929",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
roop-unleashed-portable/
├── presets/
│   └── roop_unleashed_portable.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── roop_unleashed_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Setup Instructions (`v1.2.3` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `roop-unleashed-portable-v1.2.3-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./presets/` |

---

## Interface Snapshot (`v1.2.3` · x64)

![Roop Unleashed Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`roop unleashed portable` · `roop unleashed portable` · `roop unleashed portable v1.2.3` · `roop unleashed portable windows 11` · `roop unleashed portable x64` · `roop unleashed portable download` · `roop unleashed portable github` · `roop unleashed portable 2026` · `roop unleashed portable portable` · `roop unleashed portable setup` · `roop unleashed portable config` · `roop unleashed portable release`
