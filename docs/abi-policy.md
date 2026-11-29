# GhostWire — How to Use the FFI C/C++ API

This document describes the public FFI API as of **GhostWire 1.0.12**.

GhostWire is a config-driven SOCKS5-to-WebSocket proxy library with anti-DPI
protection. It exposes a plain C API through `include/ghostwire.h` that can be
called from C, C++, Python (ctypes), or any language with FFI support.

Configuration is loaded either from a `config.json` file
(`ghostwire_proxy_create_from_file`) or from a JSON string
(`ghostwire_proxy_create`).

---

## Table of Contents

1. [API Reference](#api-reference)
2. [C Examples](#c-examples)
    - [Create from config file](#c-example-file)
    - [Monitor stats](#c-example-stats)
3. [C++ Examples](#cpp-examples)
    - [RAII wrapper](#cpp-raii)
4. [Python Examples (ctypes)](#python-examples)
5. [Using the Shared Library](#using-the-shared-library)
    - [Windows DLL](#windows-dll)
    - [Linux .so](#linux-so)
    - [macOS .dylib](#macos-dylib)
6. [Mobile Platforms](#mobile-platforms)
    - [Android](#android)
    - [iOS](#ios)
7. [Release Artifact Layout](#release-artifact-layout)
8. [Platform Compatibility](#platform-compatibility)
9. [Configure Telegram Desktop](#configure-telegram-desktop)

---

## API Reference

### Header

```c
#include <ghostwire.h>
```

### Types

```c
/* Opaque handle */
typedef struct GwProxy GwProxy;

/* Coarse proxy state */
typedef enum GhostWireProxyState {
    GHOSTWIRE_PROXY_OFFLINE  = 0,  /* stopped or all data centers unreachable */
    GHOSTWIRE_PROXY_ONLINE   = 1,  /* serving traffic normally */
    GHOSTWIRE_PROXY_DEGRADED = 2   /* serving traffic with reduced endpoints */
} GhostWireProxyState;

/* Statistics snapshot */
typedef struct GhostWireProxyStats {
    bool     running;
    uint64_t active_connections;
    uint64_t total_connections;
    uint64_t websocket_active;
    uint64_t bytes_received;
    uint64_t bytes_sent;
    uint64_t errors;
    uint64_t ip_rotations;
    uint64_t media_connections;
    uint64_t uptime_secs;
    uint64_t peak_active_connections;
    uint64_t rotation_success;
} GhostWireProxyStats;

/* Alias */
typedef GhostWireProxyStats ProxyStats;
```

### Functions

| Function | Description |
|---|---|
| `GwProxy* ghostwire_proxy_create(const char* config_json)` | Create proxy from a JSON config string |
| `GwProxy* ghostwire_proxy_create_from_file(const char* config_path)` | Create proxy from a config file |
| `void ghostwire_proxy_free(GwProxy* proxy)` | Free proxy instance |
| `int ghostwire_proxy_start(GwProxy* proxy)` | Start SOCKS5 server (0 = success, -1 = error) |
| `void ghostwire_proxy_stop(GwProxy* proxy)` | Stop SOCKS5 server |
| `GhostWireProxyState ghostwire_proxy_get_state(const GwProxy* proxy)` | Return OFFLINE, ONLINE, or DEGRADED |
| `void ghostwire_proxy_get_stats(const GwProxy* proxy, GhostWireProxyStats* out_stats)` | Fill stats struct |

All functions are `extern "C"` and safe to call from C++.

> **Migration note:** `ghostwire_proxy_is_running()` (bool) was removed in
> 1.0.6. Use `ghostwire_proxy_get_state()` instead — it reports OFFLINE,
> ONLINE, and DEGRADED.

---

## C Examples

<a id="c-example-file"></a>

### C Example — Create from config file

```c
#include <stdio.h>
#include <stdlib.h>
#include "ghostwire.h"

int main(void) {
    GwProxy* proxy = ghostwire_proxy_create_from_file("config.json");
    if (!proxy) {
        fprintf(stderr, "Failed to create proxy — check config.json\n");
        return EXIT_FAILURE;
    }

    if (ghostwire_proxy_start(proxy) != 0) {
        fprintf(stderr, "Failed to start proxy\n");
        ghostwire_proxy_free(proxy);
        return EXIT_FAILURE;
    }

    printf("SOCKS5 proxy is running.\n");
    printf("Press Enter to stop...\n");
    getchar();

    ghostwire_proxy_stop(proxy);
    ghostwire_proxy_free(proxy);
    printf("Proxy stopped.\n");
    return EXIT_SUCCESS;
}
```

Build on Linux from the unpacked archive directory with the example source
and your `config.json` next to the library.

```bash
gcc -o proxy_example proxy_example.c -I./include -L. -lghostwire -Wl,-rpath,'$ORIGIN'
```

On macOS, follow the linking commands in [macOS .dylib](#macos-dylib).

On Windows with MSVC, use the `LoadLibrary` example or generate the import
library before linking. [Windows DLL](#windows-dll)

<a id="c-example-stats"></a>

### C Example — Monitor stats

```c
#include <stdio.h>
#include <stdlib.h>
#include <inttypes.h>
#ifdef _WIN32
#  include <windows.h>
#  define SLEEP_MS(ms) Sleep(ms)
#else
#  include <unistd.h>
#  define SLEEP_MS(ms) usleep((ms) * 1000)
#endif
#include "ghostwire.h"

static const char* state_name(GhostWireProxyState s) {
    switch (s) {
        case GHOSTWIRE_PROXY_ONLINE:   return "ONLINE";
        case GHOSTWIRE_PROXY_DEGRADED: return "DEGRADED";
        default:                       return "OFFLINE";
    }
}

void print_stats(const GwProxy* proxy) {
    GhostWireProxyStats stats = {0};
    ghostwire_proxy_get_stats(proxy, &stats);
    GhostWireProxyState state = ghostwire_proxy_get_state(proxy);

    printf("\n--- GhostWire Stats ---\n");
    printf("  State:               %s\n", state_name(state));
    printf("  Running:             %s\n", stats.running ? "Yes" : "No");
    printf("  Uptime:              %" PRIu64 " s\n", stats.uptime_secs);
    printf("  Active connections:  %" PRIu64 "\n", stats.active_connections);
    printf("  Peak connections:    %" PRIu64 "\n", stats.peak_active_connections);
    printf("  Total connections:   %" PRIu64 "\n", stats.total_connections);
    printf("  WebSocket active:    %" PRIu64 "\n", stats.websocket_active);
    printf("  Bytes received:      %" PRIu64 "\n", stats.bytes_received);
    printf("  Bytes sent:          %" PRIu64 "\n", stats.bytes_sent);
    printf("  Errors:              %" PRIu64 "\n", stats.errors);
    printf("  IP rotations:        %" PRIu64 "\n", stats.ip_rotations);
    printf("  Rotation success:    %" PRIu64 "\n", stats.rotation_success);
    printf("  Media connections:   %" PRIu64 "\n", stats.media_connections);
    printf("-------------------------\n");
}

int main(void) {
    GwProxy* proxy = ghostwire_proxy_create_from_file("config.json");
    if (!proxy) {
        fprintf(stderr, "Failed to create proxy\n");
        return 1;
    }

    if (ghostwire_proxy_start(proxy) != 0) {
        fprintf(stderr, "Failed to start proxy\n");
        ghostwire_proxy_free(proxy);
        return 1;
    }

    printf("Proxy started. Monitoring for 60 seconds...\n");

    for (int i = 0; i < 6; i++) {
        SLEEP_MS(10000); /* 10 seconds */
        print_stats(proxy);
        if (ghostwire_proxy_get_state(proxy) == GHOSTWIRE_PROXY_OFFLINE) {
            printf("Proxy stopped unexpectedly!\n");
            break;
        }
    }

    ghostwire_proxy_stop(proxy);
    ghostwire_proxy_free(proxy);
    return 0;
}
```

---

<a id="cpp-examples"></a>

## C++ Examples

<a id="cpp-raii"></a>

### C++ RAII Wrapper

```cpp
#include <iostream>
#include <stdexcept>
#include <string>
#include <thread>
#include <chrono>
#include "ghostwire.h"

namespace ghostwire {

class Proxy {
public:
    explicit Proxy(const std::string& config_path) {
        handle_ = ghostwire_proxy_create_from_file(config_path.c_str());
        if (!handle_) {
            throw std::runtime_error("Failed to create proxy — check config");
        }
    }

    ~Proxy() {
        stop();
        if (handle_) {
            ghostwire_proxy_free(handle_);
            handle_ = nullptr;
        }
    }

    /* Non-copyable */
    Proxy(const Proxy&) = delete;
    Proxy& operator=(const Proxy&) = delete;

    /* Movable */
    Proxy(Proxy&& other) noexcept : handle_(other.handle_) {
        other.handle_ = nullptr;
    }
    Proxy& operator=(Proxy&& other) noexcept {
        if (this != &other) {
            stop();
            if (handle_) ghostwire_proxy_free(handle_);
            handle_ = other.handle_;
            other.handle_ = nullptr;
        }
        return *this;
    }

    void start() {
        if (ghostwire_proxy_start(handle_) != 0) {
            throw std::runtime_error("Failed to start proxy");
        }
    }

    void stop() {
        if (handle_) {
            ghostwire_proxy_stop(handle_);
        }
    }

    GhostWireProxyState state() const {
        return handle_ ? ghostwire_proxy_get_state(handle_) : GHOSTWIRE_PROXY_OFFLINE;
    }

    bool is_online() const {
        return state() == GHOSTWIRE_PROXY_ONLINE;
    }

    GhostWireProxyStats get_stats() const {
        GhostWireProxyStats stats{};
        if (handle_) {
            ghostwire_proxy_get_stats(handle_, &stats);
        }
        return stats;
    }

private:
    GwProxy* handle_ = nullptr;
};

} /* namespace ghostwire */

int main() {
    try {
        ghostwire::Proxy proxy("config.json");
        proxy.start();

        std::cout << "SOCKS5 proxy running.\n";

        for (int i = 0; i < 6; ++i) {
            std::this_thread::sleep_for(std::chrono::seconds(10));
            auto stats = proxy.get_stats();
            std::cout << "State: " << (int)proxy.state()
                      << " | Active: " << stats.active_connections
                      << " | Total: " << stats.total_connections
                      << " | Errors: " << stats.errors << '\n';
        }

        /* proxy.stop() and ghostwire_proxy_free called automatically by destructor */
        return 0;
    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() << '\n';
        return 1;
    }
}
```

Build on Linux from the unpacked archive directory.

```bash
g++ -std=c++17 -o cpp_example main.cpp -I./include -L. -lghostwire -pthread -Wl,-rpath,'$ORIGIN'
```

On macOS, use `clang++ -std=c++17` with the linking steps for C. [macOS .dylib](#macos-dylib)

On Windows with MSVC, generate the import library and link it into the C++
program. [Windows DLL](#windows-dll)

---

## Python Examples

### Python ctypes (minimal)

Run from the directory containing the library and your `config.json`.

```python
import ctypes
import sys
import time
from enum import IntEnum
from pathlib import Path

# --- Load library -----------------------------------------------------------
names = {"win32": "ghostwire.dll", "darwin": "libghostwire.dylib"}
lib = ctypes.CDLL(str(Path.cwd() / names.get(sys.platform, "libghostwire.so")))

# --- Types -------------------------------------------------------------------
class ProxyState(IntEnum):
    OFFLINE = 0
    ONLINE = 1
    DEGRADED = 2

class ProxyStats(ctypes.Structure):
    _fields_ = [
        ("running", ctypes.c_bool),
        ("active_connections", ctypes.c_uint64),
        ("total_connections", ctypes.c_uint64),
        ("websocket_active", ctypes.c_uint64),
        ("bytes_received", ctypes.c_uint64),
        ("bytes_sent", ctypes.c_uint64),
        ("errors", ctypes.c_uint64),
        ("ip_rotations", ctypes.c_uint64),
        ("media_connections", ctypes.c_uint64),
        ("uptime_secs", ctypes.c_uint64),
        ("peak_active_connections", ctypes.c_uint64),
        ("rotation_success", ctypes.c_uint64),
    ]

# --- Function signatures -----------------------------------------------------
lib.ghostwire_proxy_create.restype = ctypes.c_void_p
lib.ghostwire_proxy_create.argtypes = [ctypes.c_char_p]

lib.ghostwire_proxy_create_from_file.restype = ctypes.c_void_p
lib.ghostwire_proxy_create_from_file.argtypes = [ctypes.c_char_p]

lib.ghostwire_proxy_start.restype = ctypes.c_int
lib.ghostwire_proxy_start.argtypes = [ctypes.c_void_p]

lib.ghostwire_proxy_stop.restype = None
lib.ghostwire_proxy_stop.argtypes = [ctypes.c_void_p]

lib.ghostwire_proxy_free.restype = None
lib.ghostwire_proxy_free.argtypes = [ctypes.c_void_p]

lib.ghostwire_proxy_get_state.restype = ctypes.c_int
lib.ghostwire_proxy_get_state.argtypes = [ctypes.c_void_p]

lib.ghostwire_proxy_get_stats.restype = None
lib.ghostwire_proxy_get_stats.argtypes = [ctypes.c_void_p, ctypes.POINTER(ProxyStats)]

# --- Usage -------------------------------------------------------------------
# From a config file:
proxy = lib.ghostwire_proxy_create_from_file(b"config.json")

# Or from a JSON string:
# proxy = lib.ghostwire_proxy_create(config_json.encode("utf-8"))

if not proxy:
    raise RuntimeError("Failed to create proxy")

try:
    if lib.ghostwire_proxy_start(proxy) != 0:
        raise RuntimeError("Failed to start the proxy")
    print("Proxy running!")

    try:
        for _ in range(6):
            time.sleep(10)
            state = ProxyState(lib.ghostwire_proxy_get_state(proxy))
            stats = ProxyStats()
            lib.ghostwire_proxy_get_stats(proxy, ctypes.byref(stats))
            print(f"State: {state.name} | Active: {stats.active_connections} | Total: {stats.total_connections}")
            if state is ProxyState.OFFLINE:
                break
    finally:
        lib.ghostwire_proxy_stop(proxy)
finally:
    lib.ghostwire_proxy_free(proxy)
```

A full-featured Python wrapper (context manager, stats dataclass, state
monitoring) is provided in [`example/ghostwire.py`](../example/ghostwire.py),
and a runnable monitor script in
[`example/test_proxy.py`](../example/test_proxy.py).

---

## Using the Shared Library

### Windows DLL

The 1.0.12 Windows x86_64 build supports Windows 7 SP1 and later. [Release notes](https://github.com/momentics/GhostWire.dist/releases/tag/1.0.12)

Use `LoadLibrary` to link at runtime, or generate `ghostwire.lib` for
linking at build time.

**Option A — load dynamically at runtime (recommended):**

```c
#include <windows.h>
#include <stdio.h>
#include "ghostwire.h"

typedef GwProxy* (*create_fn)(const char*);
typedef int (*start_fn)(GwProxy*);
typedef void (*stop_fn)(GwProxy*);
typedef void (*free_fn)(GwProxy*);

int main(void) {
    HMODULE hmod = LoadLibraryA("ghostwire.dll");
    if (!hmod) {
        fprintf(stderr, "LoadLibrary failed, error %lu\n", GetLastError());
        return 1;
    }

    create_fn create = (create_fn)GetProcAddress(hmod, "ghostwire_proxy_create_from_file");
    start_fn  start  = (start_fn) GetProcAddress(hmod, "ghostwire_proxy_start");
    stop_fn   stop   = (stop_fn)  GetProcAddress(hmod, "ghostwire_proxy_stop");
    free_fn   free_p = (free_fn)  GetProcAddress(hmod, "ghostwire_proxy_free");

    if (!create || !start || !stop || !free_p) {
        fprintf(stderr, "GetProcAddress failed\n");
        FreeLibrary(hmod);
        return 1;
    }

    GwProxy* proxy = create("config.json");
    if (!proxy) {
        fprintf(stderr, "Failed to load config.json\n");
        FreeLibrary(hmod);
        return 1;
    }

    if (start(proxy) != 0) {
        fprintf(stderr, "Failed to start proxy\n");
        free_p(proxy);
        FreeLibrary(hmod);
        return 1;
    }

    puts("Proxy running. Press Enter to stop.");
    getchar();
    stop(proxy);
    free_p(proxy);
    FreeLibrary(hmod);
    return 0;
}
```

Compile with:

```bat
cl /Iinclude myprogram.c
```

Place `ghostwire.dll` next to your executable and run it from the directory
containing `config.json`.

**Option B — generate an import library, then link normally:**

Create `ghostwire.def`:

```
LIBRARY ghostwire.dll
EXPORTS
    ghostwire_proxy_create
    ghostwire_proxy_create_from_file
    ghostwire_proxy_free
    ghostwire_proxy_start
    ghostwire_proxy_stop
    ghostwire_proxy_get_state
    ghostwire_proxy_get_stats
```

Then run the MSVC `lib` tool and link as usual:

```bat
lib /def:ghostwire.def /machine:x64 /out:ghostwire.lib
cl /Iinclude proxy_example.c ghostwire.lib
```

### Linux .so

The 1.0.12 Linux x86_64 library requires glibc 2.30 or later. Build and run
from the unpacked archive directory, with `config.json` next to the library.

```bash
gcc -o myprogram myprogram.c -I./include -L. -lghostwire -Wl,-rpath,'$ORIGIN'
```

Or with explicit `dlopen`:

```c
#include <dlfcn.h>
#include <stdio.h>
#include "ghostwire.h"

int main(void) {
    void* handle = dlopen("./libghostwire.so", RTLD_NOW);
    if (!handle) {
        fprintf(stderr, "dlopen: %s\n", dlerror());
        return 1;
    }

    typedef GwProxy* (*create_fn)(const char*);
    typedef void (*free_fn)(GwProxy*);
    create_fn create = (create_fn)dlsym(handle, "ghostwire_proxy_create_from_file");
    free_fn free_proxy = (free_fn)dlsym(handle, "ghostwire_proxy_free");
    if (!create || !free_proxy) {
        fprintf(stderr, "Required GhostWire exports are missing\n");
        dlclose(handle);
        return 1;
    }

    GwProxy* proxy = create("config.json");
    if (!proxy) {
        fprintf(stderr, "Failed to load config.json\n");
        dlclose(handle);
        return 1;
    }
    /* Use the proxy here. Stop it before freeing it if you started it. */
    free_proxy(proxy);
    dlclose(handle);
    return 0;
}
```

```bash
gcc -o myprogram myprogram.c -I./include -ldl
```

### macOS .dylib

The macOS 1.0.12 archives use absolute build paths as the library install
names. After linking, point your executable at the copy beside it.

```bash
clang -o myprogram myprogram.c -I./include -L. -lghostwire
install_name_tool -change "$(otool -D ./libghostwire.dylib | sed -n '2p')" \
  '@loader_path/libghostwire.dylib' ./myprogram
codesign --force --sign - ./myprogram
```

---

## Mobile Platforms

GhostWire can be used as a local SOCKS5 proxy on mobile devices.

### Android

The 1.0.12 release ships a single `libghostwire.so` for `arm64-v8a`.

| ABI | Library path in release artifact | Status |
|---|---|---|
| `arm64-v8a` | `ghostwire-android-aarch64/libghostwire.so` | ✅ shipped |
| `armeabi-v7a` | — | not in current release |
| `x86_64` | — | not in current release |
| `x86` | — | not in current release |

Copy `libghostwire.so` into your project's `jniLibs/arm64-v8a/` directory so
Gradle packages it into the APK.

**Usage in a Java/Kotlin Android project (JNI):**

```java
public class GhostWire {
    static {
        System.loadLibrary("ghostwire");
    }

    // Native method declarations matching the C API
    public static native long proxyCreateFromFile(String configPath);
    public static native int    proxyStart(long handle);
    public static native void   proxyStop(long handle);
    public static native void   proxyFree(long handle);
    public static native int    proxyState(long handle);
}
```

**Usage from Kotlin via a native C wrapper:**

```kotlin
class GhostWireProxy(context: Context, configPath: String) {

    init {
        val file = File(context.filesDir, configPath)
        handle = nativeCreateFromFile(file.absolutePath)
    }

    fun start() {
        nativeStart(handle)
    }

    fun stop() {
        nativeStop(handle)
    }

    fun state(): Int {
        return nativeState(handle)
    }

    companion object {
        init {
            System.loadLibrary("ghostwire")
        }
    }

    private var handle: Long = 0

    private external fun nativeCreateFromFile(path: String): Long
    private external fun nativeStart(handle: Long): Int
    private external fun nativeStop(handle: Long)
    private external fun nativeState(handle: Long): Int
}
```

The Kotlin `external` functions are thin C wrappers that call the C API:

```c
#include <jni.h>
#include "ghostwire.h"

JNIEXPORT jlong JNICALL
Java_com_example_GhostWireProxy_nativeCreateFromFile(JNIEnv* env, jclass clazz, jstring path) {
    const char* p = (*env)->GetStringUTFChars(env, path, NULL);
    GwProxy* proxy = ghostwire_proxy_create_from_file(p);
    (*env)->ReleaseStringUTFChars(env, path, p);
    return (jlong)(intptr_t)proxy;
}

JNIEXPORT jint JNICALL
Java_com_example_GhostWireProxy_nativeStart(JNIEnv* env, jclass clazz, jlong handle) {
    return ghostwire_proxy_start((GwProxy*)(intptr_t)handle);
}

JNIEXPORT void JNICALL
Java_com_example_GhostWireProxy_nativeStop(JNIEnv* env, jclass clazz, jlong handle) {
    ghostwire_proxy_stop((GwProxy*)(intptr_t)handle);
}

JNIEXPORT jint JNICALL
Java_com_example_GhostWireProxy_nativeState(JNIEnv* env, jclass clazz, jlong handle) {
    return (jint)ghostwire_proxy_get_state((GwProxy*)(intptr_t)handle);
}
```

**Using from React Native / Flutter:**

The `.so` can be linked through the platform's standard FFI mechanism
(React Native TurboModules, Flutter `dart:ffi`, or Unity IL2CPP).

### iOS

The 1.0.12 release ships a single static library for `arm64` (device).

| Architecture | Library path in release artifact | Status |
|---|---|---|
| `arm64` (device) | `ghostwire-ios-aarch64/libghostwire.a` | ✅ shipped |
| `arm64` (simulator) | — | not in current release |
| `x86_64` (simulator) | — | not in current release |

**Usage in Swift:**

Add `libghostwire.a` to **Frameworks, Libraries, and Embedded Content**
in your Xcode target. Create a bridging header `GhostWire-Bridging-Header.h`:

```c
#define GHOSTWIRE_STATIC
#include "ghostwire.h"
```

Then use directly in Swift:

```swift
import Foundation

class GhostWireProxy {
    private var handle: UnsafeMutableRawPointer?

    init(configPath: String) throws {
        handle = ghostwire_proxy_create_from_file(configPath)
        guard handle != nil else {
            throw NSError(domain: "GhostWire", code: 1,
                          userInfo: [NSLocalizedDescriptionKey: "Failed to create proxy"])
        }
    }

    func start() throws {
        guard ghostwire_proxy_start(handle) == 0 else {
            throw NSError(domain: "GhostWire", code: 2,
                          userInfo: [NSLocalizedDescriptionKey: "Failed to start proxy"])
        }
    }

    func stop() {
        guard let handle = handle else { return }
        ghostwire_proxy_stop(handle)
    }

    func state() -> GhostWireProxyState {
        guard let handle = handle else { return GHOSTWIRE_PROXY_OFFLINE }
        return ghostwire_proxy_get_state(handle)
    }

    deinit {
        guard let handle = handle else { return }
        ghostwire_proxy_free(handle)
    }
}
```

Since only the device slice is shipped, add the `.a` directly to your target;
an XCFramework is not required. When simulator slices are added to the
release, combine them with:

```bash
xcodebuild -create-xcframework \
  -library <device_slice>/libghostwire.a -headers include/ \
  -library <sim_slice>/libghostwire.a -headers include/ \
  -output GhostWire.xcframework
```

---

## Release Artifact Layout

Each platform archive for 1.0.12 contains the public header, the library,
an API guide (`HOWTO`), and the license.

```
ghostwire-<platform>-<arch>/
├── include/
│   └── ghostwire.h
├── <library>          ghostwire.dll / libghostwire.so /
│                      libghostwire.dylib / libghostwire.a
├── HOWTO
└── LICENSE
```

The Windows artifact has no top-level folder — files are placed at the root
of the zip. See [platform-matrix.md](platform-matrix.md) for the exact asset
names and checksums.

---

## Platform Compatibility

| Platform | Library file | Import macro |
|---|---|---|
| Windows | `ghostwire.dll` | `GHOSTWIRE_API` = `__declspec(dllimport)` |
| Linux | `libghostwire.so` | `GHOSTWIRE_API` = visibility("default") |
| macOS | `libghostwire.dylib` | `GHOSTWIRE_API` = visibility("default") |
| Android | `libghostwire.so` | Standard JNI / `System.loadLibrary` |
| iOS | `libghostwire.a` | Define `GHOSTWIRE_STATIC` before including header |

### Using `GHOSTWIRE_STATIC`

When linking statically (e.g. iOS with `libghostwire.a`), define
`GHOSTWIRE_STATIC` **before** including the header to disable DLL import
decorations:

```c
#define GHOSTWIRE_STATIC
#include <ghostwire.h>
```

---

## Configure Telegram Desktop

Once the proxy is running:

1. Open **Telegram Desktop**
2. Go to **Settings → Advanced → Connection Type**
3. Select **SOCKS5**
4. Enter:
    - **Server:** `127.0.0.1`
    - **Port:** `1080` (or the port from your `config.json`)
    - **Login:** *(leave empty)*
    - **Password:** *(leave empty)*
5. Click **Save**

Telegram traffic will now route through GhostWire with anti-DPI protection.

---

## License

Copyright (c) 2026 @momentics. All rights reserved.

See the `LICENSE` file for terms.
