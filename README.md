# Releases

**[⬇️ VODKA-Setup.exe 0.9.1](https://buildledger.dev/vodka_gta6_pc_port)** · [win64.zip](https://buildledger.dev/vodka_gta6_pc_port) · [linux x86_64.tar.gz](https://buildledger.dev/vodka_gta6_pc_port) · [SHA256SUMS.txt](SHA256SUMS.txt)

| File | Size |
|---|---|
| VODKA-Setup.exe | 20.3 MB |
| vodka-win64.zip | 26.1 MB |
| vodka-linux-x86_64.tar.gz | 27.4 MB |

## 0.9.1 — 23.12.2026 · reload

- Ordered texture queue drain, urgent reads immediate.
- Raw Reflections option; PS5 Pro preset raised.
- Buffers returned under memory pressure.
- Headlight rings and dark-tile flicker fixed.
- Foreign saves switch in place.
- CDN fallback with SHA-256 verified updates.

## Known issues

| Build | Issue |
|---|---|
| 0.9.1 | Hurricane mission can conflict with the weather setting |
| 0.9.1 | RX 6000 under testing |

## Verify

```
Get-FileHash -Algorithm SHA256 .\VODKA-Setup.exe
```
