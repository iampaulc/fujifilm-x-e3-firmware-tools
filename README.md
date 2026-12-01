# fujifilm-x-e3-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-E3** (`FWUP0014.DAT`, v1.50).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-E3** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0014.DAT` (v1.50, 107.10 MB) |
| **Container Type** | Type 5 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `28a7786ee3cd86b44d714daaa19f82e0d61710798cffd0fa142c1a960a67830d` |
| **Decompiled Functions** | **4** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x230268.bin` | `0x230268` | 32-bit | `0xb51000` | `0xd03374` | 1 | `decompiled/stream_00_0x230268.c.gz` |
| `stream_01_0x470268.bin` | `0x470268` | 32-bit | `0x1417000` | `0x141dd58` | 1 | `decompiled/stream_01_0x470268.c.gz` |
| `stream_02_0x35426a8.bin` | `0x35426a8` | 32-bit | `0xb51000` | `0xd03454` | 1 | `decompiled/stream_02_0x35426a8.c.gz` |
| `stream_03_0x37826a8.bin` | `0x37826a8` | 32-bit | `0x1417000` | `0x1424088` | 1 | `decompiled/stream_03_0x37826a8.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0014.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0014.DAT
node open-camera-firmware.mjs unpack FWUP0014.DAT unpacked/
```
