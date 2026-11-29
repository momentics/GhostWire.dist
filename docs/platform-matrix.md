# Platform Matrix

Release targets for GhostWire **1.0.12**. [GitHub release](https://github.com/momentics/GhostWire.dist/releases/tag/1.0.12)

The download URL uses the release tag and the asset filename.

```
https://github.com/momentics/GhostWire.dist/releases/download/<version>/<asset>
```

## Shipped in 1.0.12

| Platform | Architecture | Library | Release asset |
|---|---|---|---|
| Windows | x86_64 | `ghostwire.dll` | `ghostwire-1.0.12-windows-x86_64.zip` |
| Linux | x86_64 | `libghostwire.so` | `ghostwire-1.0.12-linux-x86_64.tar.gz` |
| macOS | x86_64 | `libghostwire.dylib` | `ghostwire-1.0.12-macos-x86_64.tar.gz` |
| macOS | aarch64 (Apple Silicon) | `libghostwire.dylib` | `ghostwire-1.0.12-macos-aarch64.tar.gz` |
| Android | arm64-v8a | `libghostwire.so` | `ghostwire-1.0.12-android-aarch64.tar.gz` |
| iOS | arm64 (device) | `libghostwire.a` | `ghostwire-1.0.12-ios-aarch64.tar.gz` |

Each platform artifact also includes `include/ghostwire.h`, `HOWTO`
(API documentation), and `LICENSE`.

The Windows x86_64 build supports Windows 7 SP1 and later. [Release notes](https://github.com/momentics/GhostWire.dist/releases/tag/1.0.12)
The Linux x86_64 library requires glibc 2.30 or later.

## Auxiliary assets

| Asset | Description |
|---|---|
| `ghostwire-1.0.12-headers.zip` | Public C header (`include/ghostwire.h`), `HOWTO`, and `LICENSE` |
| `ghostwire-1.0.12.sha256` | SHA-256 checksums for the platform archives and the headers archive |
| `manifest.json` | Machine-readable release manifest (name, version, asset checksums) |

## SHA-256 checksums (1.0.12)

```
18e784bf294988ccf3184a08d299b055ebf8e321b7f233a3672378ae70f70b39  ghostwire-1.0.12-android-aarch64.tar.gz
874919e96184b867b1a8cf6ca168c3695ece188b00f2decdab428f4ab637f5e2  ghostwire-1.0.12-headers.zip
8af01dc08dd0e37db2154c0b013bc24e06cdba87e623b45b224ebdd7fc90ff78  ghostwire-1.0.12-ios-aarch64.tar.gz
ae48fc079c8cd17e178e1a8b0e086cd0557d690ae08076522cde132d546d85aa  ghostwire-1.0.12-linux-x86_64.tar.gz
e67aaec84fec609e3ad93ead07026c73cadd4cb018edbb0c77df008097168e62  ghostwire-1.0.12-macos-aarch64.tar.gz
9487963b320182af7b6ace5c852a65764a2ca1f4320f37dd5591fe4bf3a15f38  ghostwire-1.0.12-macos-x86_64.tar.gz
823dd49bc499fc2422cdc2658303b9ca872697e69e8b77e1155559e631606f5a  ghostwire-1.0.12-windows-x86_64.zip
```

On Linux, place the downloaded archive and checksum file in the same directory and run the command for that archive.

```bash
sha256sum --ignore-missing -c ghostwire-1.0.12.sha256
```

On Windows, compare the output to the checksum for the Windows ZIP above.

```powershell
Get-FileHash .\ghostwire-1.0.12-windows-x86_64.zip -Algorithm SHA256
```

## Not yet shipped

| Target | Status |
|---|---|
| Android `armeabi-v7a`, `x86_64`, `x86` | not in the current release |
| iOS `arm64` (simulator), `x86_64` (simulator) | not in the current release |
| Windows import library (`ghostwire.lib`) | not in the current release — generate from the DLL, see [abi-policy.md](abi-policy.md#windows-dll) |
