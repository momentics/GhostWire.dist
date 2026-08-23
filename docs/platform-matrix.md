# Platform Matrix

Release targets for GhostWire **1.0.11** (current release).

Asset names embed the version — replace `1.0.11` with the target version for
other releases:

```
https://github.com/momentics/GhostWire.dist/releases/download/<version>/<asset>
```

## Shipped in 1.0.11

| Platform | Architecture | Library | Release asset |
|---|---|---|---|
| Windows | x86_64 | `ghostwire.dll` | `ghostwire-1.0.11-windows-x86_64.zip` |
| Linux | x86_64 | `libghostwire.so` | `ghostwire-1.0.11-linux-x86_64.tar.gz` |
| macOS | x86_64 | `libghostwire.dylib` | `ghostwire-1.0.11-macos-x86_64.tar.gz` |
| macOS | aarch64 (Apple Silicon) | `libghostwire.dylib` | `ghostwire-1.0.11-macos-aarch64.tar.gz` |
| Android | arm64-v8a | `libghostwire.so` | `ghostwire-1.0.11-android-aarch64.tar.gz` |
| iOS | arm64 (device) | `libghostwire.a` | `ghostwire-1.0.11-ios-aarch64.tar.gz` |

Each platform artifact also includes `include/ghostwire.h`, `HOWTO`
(API documentation), and `LICENSE`.

## Auxiliary assets

| Asset | Description |
|---|---|
| `ghostwire-1.0.11-headers.zip` | Public C header only (`include/ghostwire.h`) |
| `ghostwire-1.0.11.sha256` | SHA-256 checksums for all platform artifacts |
| `manifest.json` | Machine-readable release manifest (name, version, asset checksums) |

## SHA-256 checksums (1.0.11)

```
04c8ef75c9e09ecf4d76cb869bd513cbeaf0d957d005b3ec9cbb0dd28c563068  ghostwire-1.0.11-android-aarch64.tar.gz
03c428ca287e2690f83fa82bcf157dd37536cdf5c04c78aa6fb184efe0d28d3f  ghostwire-1.0.11-headers.zip
7ce5ac34ef7c3ba314ee45544c1fab784ba949c4851149bd9e84d543d6e4793b  ghostwire-1.0.11-ios-aarch64.tar.gz
166693a4893939083c6d0d45ae56a8e884540402f380d3c9ad08c01f4529a2de  ghostwire-1.0.11-linux-x86_64.tar.gz
f472f0d75e91bd7c29f864eba268d246dd7d4603ca53904dc5e95822a6ce815d  ghostwire-1.0.11-macos-aarch64.tar.gz
f7c90ce6280fe7718bc4f5f4471f6f79da18b18932105b809d6ebe84c84a90ec  ghostwire-1.0.11-macos-x86_64.tar.gz
ae445fce9d7e8df9532e6ed56812db16cc40a8f75d36abda7238d6d28912871e  ghostwire-1.0.11-windows-x86_64.zip
```

Verify a download with:

```bash
sha256sum -c ghostwire-1.0.11.sha256
```

or on Windows:

```powershell
Get-FileHash .\ghostwire-1.0.11-windows-x86_64.zip -Algorithm SHA256
```

## Not yet shipped

| Target | Status |
|---|---|
| Android `armeabi-v7a`, `x86_64`, `x86` | not in the current release |
| iOS `arm64` (simulator), `x86_64` (simulator) | not in the current release |
| Windows import library (`ghostwire.lib`) | not in the current release — generate from the DLL, see [abi-policy.md](abi-policy.md#windows-dll) |
