[简体中文](README.zh-CN.md) | **English**

![ProbeX Embedded — One Open Debug Probe over USB, Ethernet and Wi-Fi](https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/probex-org-hero.svg)

<h2 align="center">USB, Ethernet &amp; Wi-Fi — One Debug Probe for Your Entire Bench</h2>

<p align="center">
  One open ProbeX V2.0 debug protocol · Portable probe firmware (USB / Ethernet / Wi-Fi) · Shared Rust/WASM backend · Cross-platform host suite · Native Keil MDK plugin · AI-native MCP ELF workbench
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Targets-Arm%20%7C%20RISC--V%20%7C%20WCH%20%7C%20FPGA%20%7C%20SPI%20NOR-0ea5e9" alt="Targets" />
  <img src="https://img.shields.io/badge/Access-USB%20%7C%20Ethernet%20%7C%20Wi--Fi-06b6d4" alt="Access: USB, Ethernet, Wi-Fi" />
  <img src="https://img.shields.io/badge/IDEs-Insight%20%7C%20Keil%20MDK%20%7C%20GDB-2563eb" alt="IDEs: ProbeX Insight, Keil MDK, GDB" />
  <img src="https://img.shields.io/badge/Throughput-Up%20to%203.48%20MB%2Fs-10b981" alt="Throughput" />
  <img src="https://img.shields.io/badge/Catalog-7%2C192%20Cortex--M%20Records-0284c7" alt="Cortex-M Catalog" />
  <img src="https://img.shields.io/badge/AI%20Debugging-MCP%20Ready-8b5cf6" alt="MCP Ready" />
  <img src="https://img.shields.io/badge/License-BSD--3--Clause-2ea043" alt="BSD-3-Clause" />
</p>

<p align="center">
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>Download Host Suite</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>Download Probe Firmware (HPM &amp; Pico 2)</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight/releases"><b>Try ProbeX Insight</b></a> ·
  <a href="https://github.com/probex-embedded/probex-keil-plugin/releases"><b>Keil MDK Plugin</b></a> ·
  <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

---

### Stop Stacking Single-Purpose Debuggers on Your Desk

Arm SWD, RISC-V JTAG/cJTAG, WCH adapters, FPGA download cables, standalone SPI programmers, USB-UART bridges… **ProbeX unifies them all with one open ProbeX V2.0 protocol and portable probe firmware across USB, Ethernet, and Wi-Fi**, delivering near-hardware-limit throughput and low latency across your entire bench.

- **Three Access Paths — USB, Ethernet & Wi-Fi**: Connect over USB (HSLink Pro / akaLink Lite / HPM53xx EVK / ProbeX OB / **Raspberry Pi Pico 2**), Gigabit Ethernet (HPM5E00EVK), or 2.4 GHz Wi-Fi 6 (ESP32-C6) to the same ProbeX V2.0 command engine.
- **Low-Latency Stepping & Snapshots**: 16-register stop snapshots in **403 µs** (HPM5E00EVK 50 MHz Ethernet TCP), **518 µs** (Arm SWD), **517 µs** (Arm JTAG), and **584 µs** (RISC-V 30 MHz JTAG).
- **Measured Speed & Live Capture**: Up to **3.48 MB/s** raw JTAG scan, **2.32 MB/s** Arm SWD, **2.01 MB/s** SEGGER RTT, and **381k samples/s** live capture over USB HS; **2.95 MB/s** (USB) / **2.44 MB/s** (Ethernet TCP) and **708 kSa/s** live capture at **50 MHz JTAG** on HPM5E00EVK; **1.069 MB/s** / **250 kSa/s** lossless on a $5 Pico 2 (USB FS); and **1,028 / 1,048 KiB/s** Arm SWD R/W over **Wi-Fi** on ESP32-C6 (20 MHz).
- **Unified Rust/WASM Backend & Massive MCU Catalog**: `probex-backend` powers both `probex-host-tools` and `probex-insight` (Desktop + zero-install **WebUSB/WASM** WebUI), shipping **21 Cortex-M vendors, 7,192 device/processor records, 8,085 flash banks, and 543 boards**, CMSIS-Pack / `.flm` / J-Link XML import, native Arm APv2, and software Flash breakpoints.
- **AI-Native with Human-in-the-Loop Safety**: Connect Claude Code, Cursor, Codex, or Antigravity via `probex-mcp` (29 safety-annotated tools) or ProbeX Insight's built-in MCP server, with shared lease management (`probexd`) and foreground human approval & emergency stop for high-risk actions.
- **Zero Lock-In**: Debug natively inside **Keil MDK (µVision 5)** with [**ProbeX for Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) (USB & TCP/IP probes, CMSIS-Pack/FLM Flash & RAM debug, non-intrusive Attach, Live Watch, Logic Analyzer waveforms, Event Recorder / RTX Viewer, and RP2350 on-chip ETM instruction history), use **ProbeX Insight** (Desktop / WebUI) and the portable host suite, or stay in your GDB / Rust / FPGA workflow via GDB RSP (`vFlash`) and our **OpenOCD**, **probe-rs**, and **openFPGALoader** `probex-probe` branches.

> **Try ProbeX in 60 seconds with a $5 Raspberry Pi Pico 2 (RP2350):** Download `ProbeX-Pico2-RP2350.uf2` from [Releases](https://github.com/probex-embedded/probex-firmware/releases), hold **BOOTSEL** while plugging in USB, drag-and-drop the UF2, and connect 3 wires (`GND`, `GP3 → SWDIO`, `GP4 → SWCLK`) to debug Arm, RISC-V, or WCH targets at up to **1.069 MB/s** and **250 kSa/s** lossless live sampling.

---

### Supported Probe Hardware at a Glance

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-hslink-pro.jpg" alt="HSLink Pro USB High-Speed Probe" />
      <br /><b>HSLink Pro · akaLink Lite · HPM53xx EVK</b> (USB HS)
      <br /><sub>Up to <b>3.48 MB/s</b> JTAG · <b>2.32 MB/s</b> SWD · <b>381 kSa/s</b> live capture</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-pico2.jpg" alt="Raspberry Pi Pico 2 RP2350 Probe" />
      <br /><b>Raspberry Pi Pico 2 (RP2350)</b> (USB FS · $5 Entry)
      <br /><sub>BOOTSEL UF2 · 3-wire SWD · <b>1.069 MB/s</b> · <b>250 kSa/s</b> lossless</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-ethernet.jpg" alt="HPM5E00EVK Gigabit Ethernet Probe" />
      <br /><b>HPM5E00EVK (ENET0 + USB)</b> (Gigabit Ethernet)
      <br /><sub><b>50 MHz JTAG</b>: <b>2.95 MB/s</b> USB · <b>2.44 MB/s</b> TCP · <b>708 kSa/s</b> · <b>403 µs</b> snap</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-esp32c6.jpg" alt="ESP32-C6-DevKitC-1 Wi-Fi 6 Probe" />
      <br /><b>ESP32-C6-DevKitC-1</b> (Wi-Fi 6 + BLE)
      <br /><sub>Wi-Fi 20 MHz SWD: <b>1,028 KiB/s</b> R · <b>1,048 KiB/s</b> W · Sampling &amp; RTT</sub>
    </td>
  </tr>
</table>

---

### Three Access Paths, One ProbeX V2.0 Protocol

| Path | Reference Hardware | How to Connect | Measured Performance & Notes |
| --- | --- | --- | --- |
| **USB (High Speed)** | HSLink Pro · akaLink Lite · HPM53xx EVK · ProbeX OB | USB device port, ProbeX V2.0 vendor bulk | Plug and play; up to **3.48 MB/s** raw JTAG, **2.32 MB/s** SWD, **381 kSa/s** live capture |
| **USB (Full Speed)** | **Raspberry Pi Pico 2 (RP2350)** | USB FS 12 Mbit/s · standalone BOOTSEL UF2 | Lowest-cost entry; all 6 debug transports + UART; **1.069 MB/s** SWD, **250 kSa/s** lossless sampling |
| **Ethernet** | HPM5E00EVK (ENET0 Gigabit port) | IPv4 TCP `tcp://<ip>:7799`, DHCP | **50 MHz** JTAG: **2.91 / 2.95 MB/s** USB (**2.37 / 2.44 MB/s** TCP), **708 kSa/s** JTAG / **208 kSa/s** cJTAG capture, **403 µs** 16-reg snapshot |
| **Wi-Fi** | ESP32-C6-DevKitC-1 | 2.4 GHz Wi-Fi 6 + TCP 7799 · BLE setup | **1,028 KiB/s read / 1,048 KiB/s write** (20 MHz SWD over Wi-Fi), periodic sampling & live RTT |

```sh
# USB: auto-discover or select by serial number
probex-cli --probe PXLITE-FB71D740 probe-info

# Ethernet / Wi-Fi: the same TCP port 7799
probex-cli --probe tcp://192.168.10.8:7799 probe-info
```

**ProbeX Desktop** switches between USB and TCP modes on the Debugger page and scans all local network interfaces to identify ProbeX Wi-Fi and Ethernet probes automatically. For the Wi-Fi firmware, complete the first-time 2.4 GHz setup over BLE (`PROBEX-XXXXXX`, default PoP `probex1234`), then find the assigned IP in the serial log or on your router.

> **Security notice:** ProbeX TCP (7799) currently provides no authentication or encryption. Use it only on an isolated, trusted lab LAN; never forward the port or expose it to untrusted networks.

---

### Protocol & Interface Support Matrix

| Target Category | Protocols / Interfaces | Key Capabilities |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` · `APv2` | 7,192 built-in device records, native **Keil µVision 5** plugin (Live Watch, Logic Analyzer, Event Recorder/RTX & RP2350 ETM trace), CMSIS-Pack / `.flm` / J-Link XML import, software Flash breakpoints, SEGGER RTT, live capture |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | Multi-core / multi-hart debugging, software Flash breakpoints, SEGGER RTT, live capture up to 708 kSa/s |
| **WCH QingKe** | `1-wire SDI` · `2-wire RVSWD` | CH32 flashing & debugging with live in-session `SDI → RVSWD` switch |
| **FPGA & Raw Scans** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | Multi-vendor FPGA bitstream loading, custom TAP chains, standalone FPGA programmer & `openFPGALoader` |
| **Standalone Storage** | `SPI Tunnel (JEDEC / SFDP)` | MCU-less external SPI NOR Flash identification, read/write/verify, QE bit & block protection |
| **Logs & Test Fixtures** | `SEGGER RTT` · `USB CDC UART` · `GPIO` | Bidirectional high-speed logs, serial console, pin control / timed pulses / edge capture & ordered SPI+GPIO |

---

### Measured Performance & Full-Stack Architecture

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/probex-benchmarks-en.svg" alt="ProbeX measured throughput and sampling benchmarks" />
      <br /><sub><b>Measured USB V2.0 throughput</b>: Raw JTAG 3.48 MB/s · SWD 2.32 MB/s · live capture 381k/s · Arm snapshot 518 µs</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/probex-ecosystem-en.svg" alt="ProbeX full-stack architecture and AI-assisted debugging" />
      <br /><sub><b>Open full-stack ecosystem</b>: ProbeX Insight · Keil MDK · Host Tools · <code>probex-backend</code> · portable firmware</sub>
    </td>
  </tr>
</table>

<sub>USB benchmarks measured on 30 MHz reference hardware; HPM5E00EVK reaches 50 MHz JTAG (2.95 MB/s USB, 2.44 MB/s TCP, 708 kSa/s) and ESP32-C6 reaches 1,028 / 1,048 KiB/s SWD over Wi-Fi.</sub>

---

### Core Repositories

| Repository | Role | What You Can Do |
| --- | --- | --- |
| [**probex-firmware**](https://github.com/probex-embedded/probex-firmware) | Open ProbeX protocol & portable USB probe firmware | Flash HSLink Pro, akaLink Lite, HPM53xx EVK, or **Raspberry Pi Pico 2 (RP2350)**, or port the C11 core to your own MCU |
| [**probex-firmware-esp**](https://github.com/probex-embedded/probex-firmware-esp) | Wi-Fi probe firmware (ESP32-C6) | Wireless debug & peripheral probe over TCP 7799 — **1,028 / 1,048 KiB/s** SWD over Wi-Fi, periodic sampling & RTT |
| [**probex-backend**](https://github.com/probex-embedded/probex-backend) | Shared Rust / WASM debug backend | Frontend-agnostic workspace (13 crates) powering Host Tools & Insight: 7,192 Cortex-M records, CMSIS-Pack/FLM, APv2, Flash breakpoints |
| [**probex-host-tools**](https://github.com/probex-embedded/probex-host-tools) | Cross-platform all-in-one host suite | Portable Desktop (USB/TCP + multi-NIC LAN scan), CLI, GDB Server, `probex-mcp`, `probexd`, and standalone **FPGA / SPI NOR** programmers |
| [**probex-insight**](https://github.com/probex-embedded/probex-insight) | Modern ELF debugger workbench (Desktop + WebUI) | Arm Cortex-M, RISC-V & WCH source debugging, SignalWave 200 kHz scope, RTOS/SystemView, GDB `vFlash`, WebUSB/WASM & built-in MCP |
| [**probex-keil-plugin**](https://github.com/probex-embedded/probex-keil-plugin) | Native Keil MDK (µVision 5) debugger plugin | Windows installer, bilingual guides & examples for USB/TCP Cortex-M Flash & RAM debug, Attach, Live Watch, Logic Analyzer, Event Recorder/RTX & RP2350 ETM trace |

> The Ethernet probe firmware targets the HPM5E00EVK (ENET0 + USB); its repository is not public yet. `probex-keil-plugin` distributes the Windows µVision driver binary alongside public documentation and examples.

### IDE & Debug Tool Integrations

Keep your existing IDE, debug, and programming workflows with native ProbeX V2.0 integrations:

- [**ProbeX for Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) — Direct Arm Cortex-M debugger plugin for 32-bit Keil µVision 5 on Windows (USB & TCP/IP discovery, CMSIS DFP/FLM, Live Watch, Logic Analyzer waveforms, Event Recorder/RTX, supported SWO paths & RP2350 Core 0 ETM instruction history — no external GDB server needed)
- [**OpenOCD**](https://github.com/probex-embedded/openocd) (`probex-probe` branch) — Prebuilt Linux/Windows/macOS releases for Arm, RISC-V, and WCH GDB workflows
- [**probe-rs**](https://github.com/probex-embedded/probe-rs) (`probex-probe` branch) — Native ProbeX V2.0 driver for Arm, RISC-V, and WCH debugging & flashing in Rust embedded workflows
- [**openFPGALoader**](https://github.com/probex-embedded/openFPGALoader) (`probex-probe` branch) — High-speed JTAG FPGA bitstream loading, SPI NOR programming, and Vivado XVC
