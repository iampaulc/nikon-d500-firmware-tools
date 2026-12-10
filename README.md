# Nikon D500 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (14714 functions)** for the **Nikon D500** (`D500_0140.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `D500_0140.bin` (25.41 MB)
- **SHA-256**: `3d00b66bfc04bd99a050f3b7bcd83737ed5f0248390b512d1ba6de79fd24d84e`
- **Package CRC-16**: `0x7a5f` (OK)
- **Modules**: `a1110_011601.bin`, `_wma_ver01.11.00`, `_tpcy_0009.bin`, `b1110_140.bin`
- **Ghidra 12.2 Decompilation**: **14714 functions** exported (`decompiled/b1110_140.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`b1110_140.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info D500_0140.bin
node open-camera-firmware.mjs unpack D500_0140.bin unpacked/
```
