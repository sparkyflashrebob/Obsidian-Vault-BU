---
title: "MSI Z490 + Gigabyte RTX 3060 12GB Upgrade & Install Guide"
date: 2026-12-11
type: hardware-reference
status: ordered
tags:
  - hardware
  - gpu-upgrade
  - rtx-3060
  - msi-z490
  - whisperx
  - pyannote
  - ollama
---

# 🖥️ MSI Z490 + Gigabyte RTX 3060 12GB Upgrade & Install Guide

Reference guide for installing the **Gigabyte GeForce RTX 3060 WINDFORCE OC 12G (Rev. 2.0)** (`GV-N3060WF2OC-12GD`) into this workstation without disturbing Windows or existing gear.

---

## 1. Verified PC & GPU Specifications

| Component | Verified Spec | Notes |
| :--- | :--- | :--- |
| **Motherboard** | **MSI MPG Z490 GAMING CARBON WIFI (`MS-7C73`)**, BIOS `1.D0` | [[MSI® MPG Z490 GAMING EDGE WIFI motherboard quick startE7C79v1.1]] |
| **CPU / iGPU** | **Intel Core i9-10850K** (10C/20T, Intel UHD Graphics 630) | Currently drives all 3 displays |
| **RAM** | **32 GB** | Plenty for WhisperX alignment + `pyannote` |
| **Boot Drive** | **Samsung SSD 970 EVO Plus 2TB** (**GPT / UEFI**) | All drives confirmed GPT (no Legacy/MBR conflict) |
| **PSU & Cable** | **Corsair RM850x** (850W, 80+ Gold, Fully Modular) | Matching Corsair `8-pin (6+2)` PCIe cable in hand |
| **Case** | **ASUS TUF Gaming GT501** (E-ATX Full-Tower) | Supports GPUs up to **420 mm (~16.5")** |
| **New GPU** | **Gigabyte RTX 3060 WINDFORCE OC 12G (Rev. 2.0)** | **12 GB GDDR6**, **198 mm (~7.8")**, dual-slot, **1× 8-pin** (550W rec.), **2× DP 1.4a + 2× HDMI 2.1** |

---

## 2. Three-Monitor Setup & 60 Hz Upgrade

| Display | Monitor | Current (Intel UHD 630) | With RTX 3060 12GB |
| :--- | :--- | :--- | :--- |
| `DISPLAY1` | **Samsung `S70D_S32D70xE`** (32" 4K) | `3840×2160 @ 29 Hz` (150% scale) | **DisplayPort 1.4a** → **`3840×2160 @ 60 Hz`** |
| `DISPLAY2` | **Samsung `S70D_S32D70xE`** (32" 4K) | `3840×2160 @ 30 Hz` (150% scale) | **DisplayPort 1.4a** → **`3840×2160 @ 60 Hz`** |
| `DISPLAY3` | **Sharp `SHP0FE3` (`SHARP HDMI`)** | `1920×1080 @ 59 Hz` | **HDMI 2.1** → **`1920×1080 @ 60 Hz`** |

*(Optional alternative: leave all 3 monitors plugged into the motherboard by enabling **`IGD Multi-Monitor`** in MSI BIOS so 100% of the 12 GB VRAM is dedicated to AI, though the Samsungs stay at 30 Hz.)*

---

## 3. Safe, Zero-Drama Install Checklist (MSI Z490)

1. **Before shutting down Windows**:
   - Disable **Windows Fast Startup** (*Control Panel → Power Options → Choose what the power buttons do → Change settings that are currently unavailable → uncheck Turn on fast startup*).
2. **Physical installation**:
   - Shut down completely, flip the **RM850x** switch off, and unplug the wall cord.
   - Seat the RTX 3060 firmly into the top reinforced **`PCI_E1`** slot until the latch clicks, and secure the bracket screw.
   - Plug the **Corsair `8-pin (6+2)` PCIe cable** firmly into the GPU (and into a `PCIe` port on the RM850x if not already connected).
   - Move the **2× Samsung DisplayPort** cables and **1× Sharp HDMI** cable onto the RTX 3060's rear ports.
3. **First boot — verify BIOS (`Del` key)**:
   - Confirm **Boot Mode** stays **UEFI** (do **not** switch to CSM/Legacy).
   - Confirm `Samsung SSD 970 EVO Plus 2TB` (`Windows Boot Manager`) is #1 in Boot Priority.
   - *(Optional)* Under **Settings → Advanced → Integrated Graphics Configuration**, enable **`IGD Multi-Monitor`** if you ever want Intel UHD 630 available alongside the NVIDIA card.
4. **In Windows**:
   - Boot to desktop, install the **NVIDIA Studio Driver** (stable branch for CUDA/AI).
   - Verify in PowerShell with `nvidia-smi`.
   - Open **Settings → System → Display → Advanced display** and set both Samsung 4K monitors to **60 Hz**.

---

## 4. Software & Workload Architecture
- **Home Assistant**: Stays on your always-on laptop (zero downtime from Windows updates/reboots).
- **WhisperX (`large-v3`) + `pyannote` Diarization**: Upgrade from CPU `faster-whisper (base.en)` to CUDA `float16` for flagship accuracy, word-level `[mm:ss]` alignment, and automatic speaker separation—100% private and free.
- **Local Ollama LLMs**: 12 GB VRAM runs 8B–14B quantized models cleanly for offline/private drafting and chunked summaries (let Ollama unload via `keep_alive: 0` before running heavy WhisperX batches).
