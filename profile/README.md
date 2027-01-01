[简体中文](README.zh-CN.md) | **English**

![ProbeX Embedded — Open Debug Probe & Native Toolchain over USB, Ethernet and Wi-Fi](https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/probex-org-hero.svg)

<h2 align="center">USB, Ethernet &amp; Wi-Fi — One Debug Probe for Your Entire Bench</h2>

<p align="center">
  Open ProbeX V2.0 protocol · Portable probe firmware · Rust/WASM backend · Native VS Code &amp; Keil plugins · WebUSB · MCP/ACP
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Targets-Arm%20%7C%20RISC--V%20%7C%20WCH%20%7C%20FPGA%20%7C%20SPI%20NOR-1f5f8b" alt="Targets" />
  <img src="https://img.shields.io/badge/Access-USB%20%7C%20Ethernet%20%7C%20Wi--Fi-1d6f63" alt="Access: USB, Ethernet, Wi-Fi" />
  <img src="https://img.shields.io/badge/IDEs-VS%20Code%20%7C%20Keil%20MDK%20%7C%20Insight%20%7C%20GDB-1f5f8b" alt="IDEs: VS Code, Keil MDK, ProbeX Insight, GDB" />
  <img src="https://img.shields.io/badge/Throughput-Up%20to%203.48%20MB%2Fs-1d6f63" alt="Throughput" />
  <img src="https://img.shields.io/badge/Flash-CMSIS--Pack%20%7C%20FLM%20%7C%20SW%20Breakpoints-4b6475" alt="Flash Support" />
  <img src="https://img.shields.io/badge/License-BSD--3--Clause-4b6475" alt="BSD-3-Clause" />
</p>

<p align="center">
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>Download Host Suite</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>Download Probe Firmware (HPM / RP2350 / RP2040 / MCU-Link PA6 / WCH-LinkE / CH32V317)</b></a> ·
  <a href="https://github.com/probex-embedded/probex-debug-vsc-plugin"><b>VS Code Extension</b></a> ·
  <a href="https://github.com/probex-embedded/probex-keil-plugin/releases"><b>Keil MDK Plugin</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight/releases"><b>Try ProbeX Insight</b></a> ·
  <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

---

### Core Capabilities: Arm Cortex-M & RISC-V

| Area | Arm Cortex-M | RISC-V |
| --- | --- | --- |
| **Debug Spec & Links** | **ADIv5 / ADIv6 (APv1 / APv2)**: SWD · JTAG · multi-TAP chain · `SWDv2 TARGETSEL` · APv1/APv2 core debug/R/W/RTT · Armv8-M banked regs | **Debug Spec v0.13 / v1.0 (RV32 / RV64)**: 4-wire JTAG · 2-wire cJTAG (OScan1 sliding window + packed responses) · multi-TAP · auto TAP resync · WCH in-session `SDI → RVSWD` |
| **Probe Acceleration** | 32-reg batch read (incl. FPU / MVE) · 16-reg snapshot `518 µs` · batch FPB install · step-with-snapshot · native DFP batch | Single-round-trip stop snapshot (regs + CFI stack prefetch + 3-hop pointer walk) · 16-reg snapshot `403 µs` · ordered CSR batch · Exact non-replay memory · atomic reset |
| **Multicore & Memory** | Single-probe heterogeneous multicore by AP (e.g. M85 + M33) · independent ELF / Call Stack / Watch · byte-preserving multi-bank erase · RAM ELF | Single-probe multi-hart (independent ELF / Call Stack / Watch) · SBA / D-Cache coherency guard · RAM / Flash XIP / SDRAM layouts |
| **Breakpoints & Triggers** | CMSIS-Pack / FLM flashing · Flash SW breakpoints (sector backup/coalescing/verify + Thumb emulation/displaced step) · paired DWT watchpoints | Flash SW breakpoints (sector coalescing + host emulation / `ProgBuf` step) · 1–4 slot chained triggers (R/W/X) · auto hardware slot refill |
| **IDEs & Diagnostics** | [**VS Code**](https://github.com/probex-embedded/probex-debug-vsc-plugin) / [**Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) / [**Insight**](https://github.com/probex-embedded/probex-insight) (zero GDB) · passive Attach · 381 kSa/s scope · Keil Eth/Wi-Fi & SWO-less Logic Analyzer (MEM-AP) · HardFault unwind · zero-code-change RTOS · live SystemView · RTT · SWO/ITM hardware trace · PC sampling · on-chip ETM instruction trace and execution history in Keil | [**VS Code**](https://github.com/probex-embedded/probex-debug-vsc-plugin) / [**Insight**](https://github.com/probex-embedded/probex-insight) (zero GDB) · passive Attach · up to 708 kSa/s scope · bidirectional RTT · zero-code-change RTOS · live SystemView · offline `.probex-dump` replay · HPM SDK one-click F5 |

**Shared Protocol & Backend**: One open **ProbeX V2.0** protocol across USB / Ethernet / Wi-Fi with RTT and memory reads interleaved between sample frames and probe hardware timestamps (`0.00 ns` grid jitter on AG32 FPGA); shared [`probex-backend`](https://github.com/probex-embedded/probex-backend) (Rust/WASM) powers Desktop, VS Code, zero-install **WebUSB**, and guarded **MCP / ACP** collaboration.

> **Try ProbeX in 60 seconds on hardware you already own:** Drag `ProbeX-Pico2-RP2350.uf2` or `ProbeX-Pico1-RP2040.uf2` from [Releases](https://github.com/probex-embedded/probex-firmware/releases) onto a **$4–$5 RP2350 (Pico 2) or RP2040 (Pico 1)** (`BOOTSEL` mode, 3 wires `GND`, `GP3 → SWDIO`, `GP4 → SWCLK`), or flash **NXP MCU-Link Base PA6 (`LPC55S69`)** for USB High Speed + 1.2–5 V `VTref` level shifting + 9.6 Mbps DMA SWO.

---

### Supported Probe Hardware at a Glance

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-hslink-pro.jpg" alt="HSLink Pro USB High-Speed Probe" />
      <br /><b>HSLink Pro · akaLink Lite/Pro · HPM53xx EVK</b> (USB HS)
      <br /><sub>All 6 transports · Up to <b>3.48 MB/s</b> JTAG · <b>2.32 MB/s</b> SWD · <b>381 kSa/s</b> capture</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-mculink-pa6.jpg" alt="NXP MCU-Link Base PA6 LPC55S69 Probe" />
      <br /><b>NXP MCU-Link Base PA6 (Dual-Core LPC55S69)</b> (USB HS)
      <br /><sub>1.2–5 V <code>VTref</code> level shifting · <b>2.05 MB/s</b> SWD · <b>326 kSa/s</b> · 9.6M DMA SWO · UF2</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-pico2.jpg" alt="Raspberry Pi Pico 2 RP2350 Probe" />
      <br /><b>Raspberry Pi Pico 2 (RP2350)</b> (USB FS · $5 Entry)
      <br /><sub>BOOTSEL UF2 · All 6 transports + UART · <b>1.069 MB/s</b> · <b>250 kSa/s</b> lossless</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-rp2040.jpg" alt="Raspberry Pi Pico 1 RP2040 Probe" />
      <br /><b>Raspberry Pi Pico 1 / RP2040</b> (USB FS · $4 Entry)
      <br /><sub>BOOTSEL UF2 · All 6 transports (25 MHz PIO) + UART · <b>247–285 kSa/s</b> lossless</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-ethernet.jpg" alt="HPM5E00EVK Gigabit Ethernet Probe" />
      <br /><b>HPM5E00EVK (ENET0 + USB)</b> (Gigabit Ethernet)
      <br /><sub><b>50 MHz JTAG</b>: <b>2.95 MB/s</b> USB · <b>2.44 MB/s</b> TCP · <b>708 kSa/s</b> · <b>403 µs</b> snap</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-esp32c6.jpg" alt="ESP32-C6-DevKitC-1 Wi-Fi 6 Probe" />
      <br /><b>ESP32-C6-DevKitC-1</b> (Wi-Fi 6 + BLE)
      <br /><sub>Wi-Fi 20 MHz SWD: <b>1,028 KiB/s</b> R · <b>1,048 KiB/s</b> W · Sampling &amp; RTT</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://akizukidenshi.com/img/goods/3/118065.jpg" alt="WCH-LinkE" />
      <br /><b>WCH-LinkE (CH32V305) · CH32V317</b> (USB HS / FS auto-select)
      <br /><sub>WCH RVSWD up to <b>10 MHz</b> · 4 Mbaud CDC UART · Fixed 3.3 V · WCH-LinkE factory IAP · CH32V317 custom IAP</sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

<sub><code>probex-firmware</code> also natively supports onboard <b>ProbeX OB</b> (<code>HPM5100EVKRevB</code>) and <b>AGM AG32 (<code>AG32VF303/VF407/VH407</code>)</b> with on-chip 2K-LUT FPGA hardware-paced sampling (<code>0.00 ns</code> grid jitter) and zero-SDK binary pin remapping.</sub>

---

### Three Access Paths, One ProbeX V2.0 Protocol

| Path | Reference Hardware | How to Connect | Measured Performance & Notes |
| --- | --- | --- | --- |
| **USB (High Speed)** | HSLink Pro · akaLink Lite/Pro · HPM53xx EVK · ProbeX OB | USB HS bulk, ProbeX V2.0 + TinyUF2 / CherryUF2 | Plug and play; up to **3.48 MB/s** raw JTAG, **2.32 MB/s** SWD, **381 kSa/s** live capture, DMA SWO |
| **USB (High Speed · Level-Shifted)** | **NXP MCU-Link Base PA6** (dual-core `LPC55S69`) | USB HS bulk · J3 factory `.bin` + standalone UF2 updates | Hardware `VTref` (1.2–5 V), Arm SWD/JTAG (**2.05 MB/s**, **326 kSa/s**), 9.6 Mbps DMA SWO, RISC-V JTAG/cJTAG & UART |
| **USB (Full Speed · RP2350 PIO)** | **Raspberry Pi Pico 2 (`RP2350`)** | USB FS 12 Mbit/s · standalone `BOOTSEL` UF2 | $5 entry; all 6 debug transports + UART0; 30 MHz SWD **1.069 MB/s**, **250 kSa/s** lossless PIO capture |
| **USB (Full Speed · RP2040 PIO)** | **Raspberry Pi Pico 1 / `RP2040`** | USB FS 12 Mbit/s · standalone `BOOTSEL` UF2 | $4 ubiquitous board; all 6 debug transports (0.1–25 MHz PIO) + UART0; Core 1 `0x10` **247–285 kSa/s** lossless streaming |
| **USB (Full Speed · On-Chip FPGA)** | **AGM AG32** (`AG32VF303` / `VF407` / `VH407`, `L48`/`Q32`/`L100`) | USB FS · single-file `<= 256 KiB` `.bin` (zero AGM SDK) | RV32 + 2K-LUT FPGA 16-pad binary pin remap (`ag32_pinmap.py`); **1.02 MB/s** SWD, **200–300 kSa/s** (`0.00 ns` HW grid jitter) |
| **USB (HS / FS · WCH RVSWD)** | **WCH-LinkE (`CH32V305`) · CH32V317** | HS with 8 MHz HSE (FS fallback); otherwise FS · WCH-LinkE factory IAP / CH32V317 custom IAP `.bin` | RVSWD up to 10 MHz · 4 Mbaud CDC UART · fixed 3.3 V; no Arm / JTAG / cJTAG / nRESET |
| **Ethernet** | HPM5E00EVK (ENET0 Gigabit port) | IPv4 TCP `tcp://<ip>:7799`, DHCP | **50 MHz** JTAG: **2.91 / 2.95 MB/s** USB (**2.37 / 2.44 MB/s** TCP), **708 kSa/s** JTAG / **208 kSa/s** cJTAG capture, **403 µs** 16-reg snapshot |
| **Wi-Fi** | ESP32-C6-DevKitC-1 | 2.4 GHz Wi-Fi 6 + TCP 7799 · BLE setup | **1,028 KiB/s read / 1,048 KiB/s write** (20 MHz SWD over Wi-Fi), periodic sampling & live RTT |

**ProbeX Desktop** switches between USB and TCP modes and automatically scans all local network interfaces to discover LAN probes — see [probex-host-tools](https://github.com/probex-embedded/probex-host-tools) and [probex-firmware-esp](https://github.com/probex-embedded/probex-firmware-esp) for CLI and BLE Wi-Fi setup guides.

> **Security notice:** ProbeX TCP (7799) currently provides no authentication or encryption. Use it only on an isolated, trusted lab LAN; never forward the port or expose it to untrusted networks.

---

### Protocol & Interface Support Matrix

| Target Category | Protocols / Interfaces | Key Capabilities |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` · `APv1/APv2` · `SWO` | Multi-vendor built-in Flash loaders, CMSIS-Pack/FLM, native **VS Code** & **Keil µVision 5** plugins (live waveforms, SystemView, multicore, HardFault unwind, EVR/RTX, on-chip ETM instruction trace and execution history in Keil), Flash SW breakpoints, SEGGER RTT |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | Native **VS Code** & **ProbeX Insight** source debugging, multi-hart, live SystemView & RTOS task stack unwinding, Flash SW breakpoints, SEGGER RTT, live capture up to 708 kSa/s |
| **WCH QingKe** | `1-wire SDI` · `2-wire RVSWD` | CH32 flashing & debugging with live in-session `SDI → RVSWD` switch |
| **FPGA & Raw Scans** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | Multi-vendor FPGA bitstream loading, custom TAP chains, standalone FPGA programmer & `openFPGALoader` |
| **Standalone Storage** | `SPI Tunnel (JEDEC / SFDP)` | MCU-less external SPI NOR Flash identification, read/write/verify, QE bit & block protection |
| **Logs & Test Fixtures** | `SEGGER RTT` · `SWO/ITM` · `USB CDC UART` · `GPIO` | Bidirectional high-speed logs, hardware SWO trace, serial console, pin control / timed pulses / edge capture & ordered SPI+GPIO |

---

### Measured Performance & Full-Stack Architecture

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/probex-benchmarks-en.svg" alt="ProbeX measured throughput and sampling benchmarks" />
      <br /><sub><b>Measured USB V2.0 throughput</b>: Raw JTAG 3.48 MB/s · SWD 2.32 MB/s · live capture 381k/s · Arm snapshot 518 µs</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/probex-ecosystem-en.svg" alt="ProbeX full-stack architecture and tool integrations" />
      <br /><sub><b>Open full-stack ecosystem</b>: Insight · VS Code · Keil MDK · Host Tools · <code>probex-backend</code> · portable firmware</sub>
    </td>
  </tr>
</table>

<sub>USB benchmarks measured on 30 MHz reference hardware; HPM5E00EVK reaches 50 MHz JTAG (2.95 MB/s USB, 2.44 MB/s TCP, 708 kSa/s), MCU-Link PA6 reaches 2.05 MB/s SWD, AG32 FPGA delivers 0.00 ns grid-jitter paced sampling, and ESP32-C6 reaches 1,028 / 1,048 KiB/s SWD over Wi-Fi.</sub>

---

### Core Repositories

| Repository | Role | What You Can Do |
| --- | --- | --- |
| [**probex-firmware**](https://github.com/probex-embedded/probex-firmware) | Open ProbeX protocol & portable USB probe firmware | Flash HSLink Pro, akaLink Lite/Pro, HPM53xx, **MCU-Link Base PA6**, **RP2350 (Pico 2)**, **RP2040 (Pico 1)**, **AGM AG32**, **WCH-LinkE / CH32V317**, or port the C11 core to your own MCU |
| [**probex-firmware-esp**](https://github.com/probex-embedded/probex-firmware-esp) | Wi-Fi probe firmware (ESP32-C6) | Wireless debug & peripheral probe over TCP 7799 — **1,028 / 1,048 KiB/s** SWD over Wi-Fi, periodic sampling & RTT |
| [**probex-backend**](https://github.com/probex-embedded/probex-backend) | Shared Rust / WASM debug backend | Frontend-agnostic workspace (13 crates) powering Host Tools & Insight: multi-vendor Flash loaders, CMSIS-Pack/FLM, APv1/APv2, Flash breakpoints & instruction stepping |
| [**probex-host-tools**](https://github.com/probex-embedded/probex-host-tools) | Cross-platform all-in-one host suite | Portable Desktop (USB/TCP + multi-NIC LAN scan), CLI, GDB Server, `probex-mcp`, `probexd`, and standalone **FPGA / SPI NOR** programmers |
| [**probex-insight**](https://github.com/probex-embedded/probex-insight) | Modern ELF debugger workbench (Desktop + WebUI) | Arm Cortex-M, RISC-V & WCH source debugging, SignalWave 200 kHz scope, RTOS/SystemView, GDB `vFlash`, WebUSB/WASM & built-in MCP |
| [**probex-debug-vsc-plugin**](https://github.com/probex-embedded/probex-debug-vsc-plugin) | Native VS Code debugger extension (Windows / Linux / macOS) | Zero-GDB Cortex-M & RISC-V debugging, probe-timed oscilloscope, passive Attach, RTT, SWO/ITM, live SystemView RTOS timelines, multicore & VS Code LM / ACP AI export |
| [**probex-keil-plugin**](https://github.com/probex-embedded/probex-keil-plugin) | Native Keil MDK (µVision 5) debugger plugin | Windows installer, bilingual guides & examples for USB/TCP Cortex-M Flash & RAM debug, Attach, Live Watch, Logic Analyzer, Event Recorder/RTX, SWO/ITM hardware trace, PC sampling, and on-chip ETM instruction history |

> The Ethernet probe firmware targets the HPM5E00EVK (ENET0 + USB); its repository is not public yet. `probex-keil-plugin` distributes the Windows µVision driver binary alongside public documentation and examples.

### IDE & Debug Tool Integrations

Keep your existing IDE, debug, and programming workflows with native ProbeX V2.0 integrations:

- [**ProbeX Debug for VS Code**](https://github.com/probex-embedded/probex-debug-vsc-plugin) — Cross-platform native Cortex-M & RISC-V extension (zero GDB, probe-timed scope, RTT/SWO, live SystemView & controlled AI export)
- [**ProbeX for Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) — Native Arm Cortex-M AGDI plugin for Windows Keil µVision 5 (USB/TCP, Live Watch, Logic Analyzer, EVR/RTX). Review executed instructions with on-chip ETM trace without a dedicated external trace probe.
- [**OpenOCD**](https://github.com/probex-embedded/openocd) (`probex-probe` branch) — Prebuilt Linux/Windows/macOS releases for Arm, RISC-V, and WCH GDB workflows
- [**probe-rs**](https://github.com/probex-embedded/probe-rs) (`probex-probe` branch) — Native ProbeX V2.0 driver for Rust embedded debugging and flashing
- [**openFPGALoader**](https://github.com/probex-embedded/openFPGALoader) (`probex-probe` branch) — High-speed JTAG FPGA bitstream loading, SPI NOR programming, and Vivado XVC
