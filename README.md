# GhostWire

**SOCKS5-to-masked HTTPS proxy with anti-DPI protection.**

GhostWire is a config-driven proxy library that tunnels SOCKS5 connections through masked HTTPS, providing DPI analysis resistance. It exposes a plain C FFI API for integration into C, C++, Python, Kotlin, Swift, and other languages.

---

## What is GhostWire?

GhostWire is a **binary library**, not a standalone application. It embeds into your projects and provides:

- **SOCKS5 proxy** — accepts standard SOCKS5 connections
- **masked HTTPS tunnel** — converts traffic to masked HTTPS for DPI bypass
- **Real-time statistics** — monitoring connections, traffic, and errors
- **Cross-platform** — Windows, Linux, macOS, Android, iOS

---

## Who is this repository for?

The **GhostWire.dist** repository is the public distribution channel for **prebuilt binary artifacts**. It does **not contain source code**.

Here you will find:

| Section | Description |
|---|---|
| [GitHub Releases](https://github.com/momentics/GhostWire.dist/releases) | Prebuilt binary files for all supported platforms |
| [`docs/abi-policy.md`](docs/abi-policy.md) | Full FFI C/C++ API documentation with examples for C, C++, Python |
| [`docs/platform-matrix.md`](docs/platform-matrix.md) | Supported platforms and architectures matrix |
| [`docs/LICENSE`](docs/LICENSE) | Licensing terms |
| [`example/`](example/) | Python example with a config and GhostWire 1.0.12 libraries for Windows and Linux x86_64 |
| [`install/`](install/) | Scripts for programmatic release downloading |

---

## Quick Start

### 1. Download a Release

Go to [Releases](https://github.com/momentics/GhostWire.dist/releases) and pick the latest version.

Or use the automated install scripts:

**PowerShell (Windows):**

```powershell
.\install\fetch.ps1 -Version 1.0.12 -Asset ghostwire-1.0.12-windows-x86_64.zip
```

**Shell (Linux x86_64)**

```bash
sh ./install/fetch.sh 1.0.12 ghostwire-1.0.12-linux-x86_64.tar.gz
```

Asset names and SHA-256 checksums for all platforms are listed in the
[platform matrix](docs/platform-matrix.md).

### 2. Link the Library

Extract the platform archive and use the bundled `include/ghostwire.h` for C or C++.
Run the examples from the directory containing the library and `config.json`.
Use the [example configuration](example/config.json) to get started.

**C (minimal example):**

```c
#include <stdio.h>
#include "ghostwire.h"

int main(void) {
    GwProxy* proxy = ghostwire_proxy_create_from_file("config.json");
    if (!proxy) return 1;

    if (ghostwire_proxy_start(proxy) != 0) {
        ghostwire_proxy_free(proxy);
        return 1;
    }
    puts("Proxy running. Press Enter to stop.");

    getchar();  /* Runs until you press Enter */

    ghostwire_proxy_stop(proxy);
    ghostwire_proxy_free(proxy);
    return 0;
}
```

**Python (ctypes):**

```python
import ctypes
import sys
from pathlib import Path

names = {"win32": "ghostwire.dll", "darwin": "libghostwire.dylib"}
lib = ctypes.CDLL(str(Path.cwd() / names.get(sys.platform, "libghostwire.so")))
lib.ghostwire_proxy_create_from_file.argtypes = [ctypes.c_char_p]
lib.ghostwire_proxy_create_from_file.restype = ctypes.c_void_p
lib.ghostwire_proxy_start.argtypes = [ctypes.c_void_p]
lib.ghostwire_proxy_start.restype = ctypes.c_int
lib.ghostwire_proxy_stop.argtypes = [ctypes.c_void_p]
lib.ghostwire_proxy_stop.restype = None
lib.ghostwire_proxy_free.argtypes = [ctypes.c_void_p]
lib.ghostwire_proxy_free.restype = None

proxy = lib.ghostwire_proxy_create_from_file(b"config.json")
if not proxy:
    raise RuntimeError("Failed to load config.json")

try:
    if lib.ghostwire_proxy_start(proxy) != 0:
        raise RuntimeError("Failed to start the proxy")
    try:
        input("Proxy running. Press Enter to stop.")
    finally:
        lib.ghostwire_proxy_stop(proxy)
finally:
    lib.ghostwire_proxy_free(proxy)
```

Full examples for C, C++, and Python are in [`docs/abi-policy.md`](docs/abi-policy.md).

### 3. Configure Telegram Desktop

Once GhostWire is running:

1. **Telegram Desktop → Settings → Advanced → Connection Type**
2. Select **SOCKS5**
3. Enter:
   - **Server:** `127.0.0.1`
   - **Port:** `1080` (or your port from `config.json`)
   - **Login / Password:** leave empty
4. Click **Save**

---

## Supported Platforms

| Platform | Architecture | Format | Status (1.0.12) |
|---|---|---|---|
| **Windows** | x86_64 | `.dll` | ✅ Windows 7 SP1 and later |
| **Linux** | x86_64 | `.so` | ✅ glibc 2.30 or later |
| **macOS** | x86_64 | `.dylib` | ✅ |
| **macOS** | aarch64 (Apple Silicon) | `.dylib` | ✅ |
| **Android** | arm64-v8a | `.so` | ✅ |
| **Android** | armeabi-v7a | `.so` | ⏳ not in current release |
| **Android** | x86_64 | `.so` | ⏳ not in current release |
| **Android** | x86 | `.so` | ⏳ not in current release |
| **iOS** | arm64 (device) | `.a` | ✅ |
| **iOS** | arm64 (simulator) | `.a` | ⏳ not in current release |
| **iOS** | x86_64 (simulator) | `.a` | ⏳ not in current release |

Details in [`docs/platform-matrix.md`](docs/platform-matrix.md).

---

## API Overview

The library exposes a **C API** via `ghostwire.h`:

| Function | Description |
|---|---|
| `ghostwire_proxy_create(json)` | Create proxy from a JSON config string |
| `ghostwire_proxy_create_from_file(path)` | Create proxy from config file |
| `ghostwire_proxy_start(proxy)` | Start SOCKS5 server |
| `ghostwire_proxy_stop(proxy)` | Stop SOCKS5 server |
| `ghostwire_proxy_free(proxy)` | Free resources |
| `ghostwire_proxy_get_state(proxy)` | Get state (OFFLINE / ONLINE / DEGRADED) |
| `ghostwire_proxy_get_stats(proxy, &out)` | Get statistics (connections, traffic, errors) |

All functions are `extern "C"` and safe to call from C++.

Full documentation with integration examples for **C**, **C++**, **Python**, **Android (JNI/Kotlin)**, and **iOS (Swift)** — see [`docs/abi-policy.md`](docs/abi-policy.md).

---

## Configuration

GhostWire operates alongside a `config.json` file that defines:

- `datacenters` — Telegram data center list: WebSocket endpoints
  (hostname, media hostname, path, port, protocol) and pinned IP endpoints
  with SNI
- `ip_detection` — Telegram IP ranges (CIDR) and the IP → DC mapping used
  for routing and availability checks

A working example config is provided in
[`example/config.json`](example/config.json).

In 1.0.12, the default WebSocket connection timeout is 2 seconds.
Availability checks evaluate each data center independently. [Release notes](https://github.com/momentics/GhostWire.dist/releases/tag/1.0.12)

---

## License

The library is distributed **free of charge** in binary form and may be used in personal and commercial projects.

**Allowed:**

- Freely distribute binary files
- Use in personal and commercial projects without additional fees

**Prohibited:**

- Reverse engineering, decompilation, disassembly
- Attempts to obtain source code
- Creating derivative works based on source code

Full license text — in [`docs/LICENSE`](docs/LICENSE).

---

## Repository Structure

```
.
├── README.md                 ← This file
├── README_ru.md              ← Russian version
├── docs/
│   ├── abi-policy.md         ← FFI API documentation with examples
│   ├── platform-matrix.md    ← Platform compatibility matrix
│   └── LICENSE               ← License terms
├── example/
│   ├── config.json           ← Working example config
│   ├── ghostwire.dll         ← Prebuilt library (Windows)
│   ├── libghostwire.so       ← Prebuilt library (Linux)
│   ├── ghostwire.py          ← Full-featured Python wrapper
│   └── test_proxy.py         ← Runnable test/monitor script
├── install/
│   ├── fetch.ps1             ← PowerShell script for downloading releases
│   └── fetch.sh              ← Bash script for downloading releases
└── manifests/                ← CI/CD metadata
```

---

## Questions & Feedback

For licensing inquiries, bug reports, and suggestions, please open an [Issue](https://github.com/momentics/GhostWire.dist/issues) or contact @momentics directly.
