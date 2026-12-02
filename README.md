# Fujifilm X-E3 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (4 functions)** for the **Fujifilm X-E3** (Unknown, Type 5) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0014.DAT` (v1.50, 107.10 MB)
- **SHA-256**: `28a7786ee3cd86b44d714daaa19f82e0d61710798cffd0fa142c1a960a67830d`
- **Ghidra 12.2 Decompilation**: **4 functions** exported across 4 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (4 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x230268.bin` | `0x230268` | 32-bit | `0xb51000` | `0xd03374` | 1 | `decompiled/stream_00_0x230268.c.gz` |
| `stream_01_0x470268.bin` | `0x470268` | 32-bit | `0x1417000` | `0x141dd58` | 1 | `decompiled/stream_01_0x470268.c.gz` |
| `stream_02_0x35426a8.bin` | `0x35426a8` | 32-bit | `0xb51000` | `0xd03454` | 1 | `decompiled/stream_02_0x35426a8.c.gz` |
| `stream_03_0x37826a8.bin` | `0x37826a8` | 32-bit | `0x1417000` | `0x1424088` | 1 | `decompiled/stream_03_0x37826a8.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0014.DAT
node open-camera-firmware.mjs unpack FWUP0014.DAT unpacked/
```
