[简体中文](README.zh-CN.md) | **English**

![ProbeX Embedded — One Open Debug Probe over USB, Ethernet and Wi-Fi](https://raw.githubusercontent.com/probex-embedded/.github/main/profile/assets/probex-org-hero.svg)

<h2 align="center">USB, Ethernet &amp; Wi-Fi — One Debug Probe for Your Entire Bench</h2>

<p align="center">
  One open ProbeX V2.0 debug protocol · Portable probe firmware (USB / Ethernet / Wi-Fi) · Cross-platform host suite · AI-native MCP ELF debug workbench
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Targets-Arm%20%7C%20RISC--V%20%7C%20WCH%20%7C%20FPGA%20%7C%20SPI%20NOR-0ea5e9" alt="Targets" />
  <img src="https://img.shields.io/badge/Access-USB%20%7C%20Ethernet%20%7C%20Wi--Fi-06b6d4" alt="Access: USB, Ethernet, Wi-Fi" />
  <img src="https://img.shields.io/badge/Throughput-Up%20to%203.48%20MB%2Fs-10b981" alt="Throughput" />
  <img src="https://img.shields.io/badge/AI%20Debugging-MCP%20Ready-8b5cf6" alt="MCP Ready" />
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-475569" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-BSD--3--Clause-2ea043" alt="BSD-3-Clause" />
</p>

<p align="center">
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>Download Host Suite</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>Download Probe Firmware</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight"><b>Try ProbeX Insight</b></a> ·
  <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

---

### Stop Stacking Single-Purpose Debuggers on Your Desk

Arm SWD, RISC-V JTAG/cJTAG, WCH adapters, FPGA download cables, standalone SPI programmers, USB-UART bridges… **ProbeX unifies them all with one open ProbeX V2.0 protocol and probe firmware, with USB, Ethernet and Wi-Fi access paths**; hot bus operations are offloaded to the probe firmware for near-hardware-limit throughput and low latency.

- **Three Access Paths: USB, Ethernet & Wi-Fi**: Connect over a USB cable, a network cable or Wi-Fi to the same ProbeX V2.0 command engine—USB on HSLink Pro / akaLink Lite / HPM53xx EVK / ProbeX OB, Ethernet on the HPM5E00EVK, and Wi-Fi on the ESP32-C6. On the target side, all paths cover Arm, RISC-V, WCH debugging plus standalone SPI NOR, multi-vendor FPGAs, and RTT/UART/GPIO peripherals (see the protocol matrix below).
- **Firmware-Native Debug Primitives**: Offload hot debug sequences into the probe—`STOP_SNAPSHOT` / `WAIT_STOP_SNAPSHOT` capture registers and stack context in one exchange (**584 µs** for 16 RISC-V registers, **1.66 ms** on Arm SWD), while `DM_READV`, `DM_WALK`, and packed OScan1 windows slash step, watch, and AI-context latency.
- **Measured Speed & Live Capture**: Up to **3.48 MB/s** raw JTAG scan, **2.32 MB/s** Arm SWD, **1.85 MB/s** RISC-V JTAG, **2.01 MB/s** SEGGER RTT, and **381k samples/s** non-intrusive live memory capture without halting the CPU (**49,536 sets/s** across 4 discontiguous RISC-V regions).
- **AI-Native with Human-in-the-Loop Safety**: Connect Claude Code, Cursor, Codex, or Antigravity via `probex-mcp` (29 safety-annotated tools) or ProbeX Insight's built-in MCP server, with shared lease management (`probexd`) and foreground human approval & emergency stop for high-risk actions.
- **Modern Workbench & Zero Lock-In**: Use the portable host bundle and **ProbeX Insight**, or stay in your favorite IDE via GDB RSP and our upstream **OpenOCD**, **probe-rs**, and **openFPGALoader** branches.

---

### Three Access Paths, One ProbeX V2.0 Protocol

| Path | Reference Hardware | How to Connect | Notes |
| --- | --- | --- | --- |
| **USB** | HSLink Pro · akaLink Lite · HPM53xx EVK · ProbeX OB | USB device port, ProbeX V2.0 vendor bulk | Plug and play; highest measured throughput; firmware maintenance and updates use USB |
| **Ethernet** | HPM5E00EVK (ENET0 Gigabit port) | IPv4 TCP `tcp://<ip>:7799`, DHCP by default | Shares the same command engine with USB; one host at a time |
| **Wi-Fi** | ESP32-C6-DevKitC-1 | 2.4 GHz Wi-Fi 6 + TCP 7799; BLE for first-time provisioning | Wireless deployment, optional mDNS; uses ProbeX V2.0 over TCP 7799 like Ethernet |

```sh
# USB: auto-discover or select by serial number
probex-cli --probe PXLITE-FB71D740 probe-info

# Ethernet / Wi-Fi: the same TCP port 7799
probex-cli --probe tcp://192.168.10.8:7799 probe-info
```

**ProbeX Desktop** switches between USB and TCP modes on the Debugger page and can scan the local subnet for ProbeX probes; `probex-cli` connects directly with `--probe tcp://<ip>:7799`. For the Wi-Fi firmware, complete the first-time 2.4 GHz provisioning over BLE (`PROBEX-XXXXXX`, default PoP `probex1234`), then find the assigned IP in the serial log or on your router.

> **Security notice:** ProbeX TCP (7799) currently provides no authentication or encryption. Use it only on an isolated, trusted lab LAN; never forward the port or expose it to untrusted networks.

---

### Protocol & Interface Support Matrix

| Target Category | Protocols / Interfaces | Key Capabilities |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` | Flashing & stepping, CMSIS-Pack / `.flm` import, high-speed SEGGER RTT, live capture |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | Multi-core / multi-hart debugging, packed primitives & OScan1 windowing, SEGGER RTT, live capture |
| **WCH QingKe** | `1-wire SDI` · `2-wire RVSWD` | CH32 flashing & debugging with live in-session `SDI → RVSWD` switch |
| **FPGA & Raw Scans** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | Multi-vendor FPGA bitstream loading, custom TAP chains, standalone FPGA programmer & `openFPGALoader` |
| **Standalone Storage** | `SPI Tunnel (JEDEC / SFDP)` | MCU-less external SPI NOR Flash identification, read/write/verify, QE bit & block protection |
| **Logs & Test Fixtures** | `SEGGER RTT` · `USB CDC UART` · `GPIO` | Bidirectional high-speed logs, serial console, pin control / timed pulses / edge capture & ordered SPI+GPIO |

---

### Measured Performance & Full-Stack Architecture

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/probex-embedded/.github/main/profile/assets/probex-benchmarks-en.svg" alt="ProbeX measured throughput and sampling benchmarks" />
      <br /><sub><b>Measured USB V2.0 throughput</b>: Raw JTAG 3.48 MB/s · SWD 2.32 MB/s · live capture 381k/s</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/probex-embedded/.github/main/profile/assets/probex-ecosystem-en.svg" alt="ProbeX full-stack architecture and AI-assisted debugging" />
      <br /><sub><b>Open full-stack ecosystem</b>: ProbeX Insight · Host Tools · AI MCP human approval · portable probe firmware</sub>
    </td>
  </tr>
</table>

<sub>Measured on the USB link; Ethernet and Wi-Fi share the same command engine and ProbeX V2.0 protocol, and actual throughput depends on the network link and target interface.</sub>

---

### Core Repositories

| Repository | Role | What You Can Do |
| --- | --- | --- |
| [**probex-firmware**](https://github.com/probex-embedded/probex-firmware) | Open ProbeX protocol & portable USB probe firmware | Pick a supported probe (HSLink Pro / akaLink Lite / HPM53xx EVK), flash firmware, or port the core to your own MCU |
| [**probex-firmware-esp**](https://github.com/probex-embedded/probex-firmware-esp) | Wi-Fi probe firmware (ESP32-C6) | Flash Wi-Fi debug and peripheral probe firmware for ESP32-C6, with BLE provisioning, TCP 7799 access and optional mDNS |
| [**probex-host-tools**](https://github.com/probex-embedded/probex-host-tools) | Cross-platform all-in-one host suite | Download portable Desktop, CLI, GDB Server, `probex-mcp`, `probexd`, and standalone **FPGA / SPI NOR** programmers; Desktop includes USB/TCP switching and LAN scanning |
| [**probex-insight**](https://github.com/probex-embedded/probex-insight) | Modern open-source ELF debugger workbench | Source-level optimized-code DWARF debugging, Live Watch, SignalWave real-time scope, RTOS/SystemView & safe AI collaboration |

> The Ethernet probe firmware targets the HPM5E00EVK (ENET0 + USB); its repository is not public yet.

### Existing Toolchain Integrations

The `probex-probe` branches below add native ProbeX USB V2.0 support so you can keep your existing workflow:

- [**OpenOCD**](https://github.com/probex-embedded/openocd) — Debug Arm, RISC-V, and WCH targets in standard GDB workflows
- [**probe-rs**](https://github.com/probex-embedded/probe-rs) — Native probe discovery and Arm/RISC-V debugging in the Rust embedded toolchain
- [**openFPGALoader**](https://github.com/probex-embedded/openFPGALoader) — High-speed JTAG FPGA bitstream loading, SPI NOR programming, and Vivado XVC
