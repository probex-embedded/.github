[English](README.md) | **简体中文**

![ProbeX Embedded — One Open Debug Probe over USB, Ethernet and Wi-Fi](https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/probex-org-hero.svg)

<h2 align="center">USB、网口、Wi-Fi 三路接入，统一你的整个嵌入式实验台</h2>

<p align="center">
  同一套开源 ProbeX V2.0 调试协议 · 可移植探针固件（USB / 以太网 / Wi-Fi）· 共享 Rust/WASM 后端 · 跨平台全能上位机 · Keil MDK 原生插件 · 原生 AI 协同（MCP）ELF 工作台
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
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>下载上位机套件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>下载探针固件（HPM &amp; Pico 2）</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight/releases"><b>体验 ProbeX Insight</b></a> ·
  <a href="https://github.com/probex-embedded/probex-keil-plugin/releases"><b>Keil MDK 插件</b></a> ·
  <a href="README.md"><b>English</b></a>
</p>

---

### 告别桌上堆满单用途调试器

Arm SWD、RISC-V JTAG/cJTAG、WCH 专用线、FPGA 下载器、独立 SPI 烧录器、USB 转串口……**ProbeX 用一套开源 ProbeX V2.0 协议与可移植探针固件将其全部整合，并同时支持 USB、以太网与 Wi-Fi 三条接入通路**，在各类目标上提供接近硬件极限的吞吐与低延迟体验。

- **USB、网口、Wi-Fi 三路接入**：USB（HSLink Pro / akaLink Lite / HPM53xx EVK / ProbeX OB / **Raspberry Pi Pico 2**）、千兆以太网（HPM5E00EVK）或 2.4 GHz Wi-Fi 6（ESP32-C6）均接入同一套 ProbeX V2.0 命令引擎。
- **极低延迟单步与停机快照**：16 寄存器停机快照仅需 **403 µs**（HPM5E00EVK 50 MHz 以太网 TCP）、**518 µs**（Arm SWD）、**517 µs**（Arm JTAG）、**584 µs**（RISC-V 30 MHz JTAG）。
- **硬件级实测高速与不停机采样**：USB 高速下 Raw JTAG 达 **3.48 MB/s**，Arm SWD 达 **2.32 MB/s**，SEGGER RTT 达 **2.01 MB/s**，定时采样达 **381 kSa/s**；**HPM5E00EVK（50 MHz JTAG）** 实测 **2.95 MB/s**（USB）/ **2.44 MB/s**（以太网 TCP）与 **708 kSa/s** 连续采样；30 元级 **Pico 2（USB FS）** 达 **1.069 MB/s** 与 **250 kSa/s** 零丢包采样；无线 **ESP32-C6（Wi-Fi 6）** 20 MHz SWD 实测读 **1,028 KiB/s**、写 **1,048 KiB/s**。
- **统一 Rust/WASM 后端与海量内置器件库**：`probex-backend` 同时驱动 `probex-host-tools` 与 `probex-insight`（桌面端 + 免安装 **WebUSB/WASM** 网页版），内置 **21 家厂商、7,192 条 Cortex-M 器件/处理器记录、8,085 个 Flash Bank 与 543 款开发板**，支持 CMSIS-Pack / `.flm` / J-Link XML 导入、原生 Arm APv2 与 Flash 软件断点。
- **原生 AI 协同硬件调试（MCP + 人工安全闸门）**：内置 `probex-mcp`（29 个带安全标注的 MCP 工具）与 ProbeX Insight 内置 MCP，无缝接入 **Claude Code、Cursor、Codex、Antigravity**。配合本地守护进程 `probexd`，多工具与 AI 共享同一支探针，高风险操作由桌面端**人工审批并支持一键急停**。
- **开放生态，零锁定**：既可通过 [**ProbeX for Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) 在 **Keil µVision 5** 中直接原生调试（支持 USB 与网络探针、CMSIS-Pack/FLM Flash 与 RAM 调试、无损 Attach、Live Watch、Logic Analyzer 实时变量波形、Event Recorder / RTX Viewer 及 RP2350 片上 ETM 指令历史），也可使用 **ProbeX Insight**（桌面端 / 网页版）与跨平台全能套件，或通过 GDB RSP（含 `vFlash`）及 **OpenOCD**、**probe-rs**、**openFPGALoader** 的 `probex-probe` 分支沿用熟悉的开发流程。

> **60 秒把一块 Raspberry Pi Pico 2（RP2350）变成全能调试器**：从 [Releases](https://github.com/probex-embedded/probex-firmware/releases) 下载 `ProbeX-Pico2-RP2350.uf2`，按住 **BOOTSEL** 插入 USB 并拖入 UF2，仅接 3 根线（`GND`、`GP3 → SWDIO`、`GP4 → SWCLK`）即可调试 Arm / RISC-V / WCH，实测 **1.069 MB/s** 读写与 **250 kSa/s** 零丢包采样。

---

### 支持的探针硬件一览

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-hslink-pro.jpg" alt="HSLink Pro 高速 USB 探针" />
      <br /><b>HSLink Pro · akaLink Lite · HPM53xx EVK</b>（USB 高速 HS）
      <br /><sub>Raw JTAG <b>3.48 MB/s</b> · SWD <b>2.32 MB/s</b> · 采样 <b>381 kSa/s</b></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-pico2.jpg" alt="Raspberry Pi Pico 2 RP2350 探针" />
      <br /><b>Raspberry Pi Pico 2 (RP2350)</b>（USB 全速 FS · 30 元级入门）
      <br /><sub>BOOTSEL 拖入 UF2 · 3 线 SWD · <b>1.069 MB/s</b> · <b>250 kSa/s</b> 零丢包</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-ethernet.jpg" alt="HPM5E00EVK 千兆以太网探针" />
      <br /><b>HPM5E00EVK（ENET0 + USB）</b>（千兆以太网）
      <br /><sub><b>50 MHz JTAG</b>：USB <b>2.95 MB/s</b> · TCP <b>2.44 MB/s</b> · <b>708 kSa/s</b> · <b>403 µs</b> 快照</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/board-esp32c6.jpg" alt="ESP32-C6-DevKitC-1 Wi-Fi 6 探针" />
      <br /><b>ESP32-C6-DevKitC-1</b>（Wi-Fi 6 + BLE）
      <br /><sub>Wi-Fi 20 MHz SWD：读 <b>1,028 KiB/s</b> · 写 <b>1,048 KiB/s</b> · 采样 &amp; RTT</sub>
    </td>
  </tr>
</table>

---

### 三种接入通路，同一套 ProbeX V2.0 协议

| 通路 | 参考硬件 | 连接方式 | 实测性能与说明 |
| --- | --- | --- | --- |
| **USB（高速 HS）** | HSLink Pro · akaLink Lite · HPM53xx EVK · ProbeX OB | USB 设备口，ProbeX V2.0 厂商批量传输 | 即插即用；Raw JTAG 达 **3.48 MB/s**、SWD **2.32 MB/s**、采样 **381 kSa/s** |
| **USB（全速 FS）** | **Raspberry Pi Pico 2 (RP2350)** | USB FS 12 Mbit/s · 独立 BOOTSEL UF2 | 最低门槛上手；全 6 种调试协议 + UART；**1.069 MB/s** SWD，**250 kSa/s** 零丢包采样 |
| **以太网** | HPM5E00EVK（ENET0 千兆网口） | IPv4 TCP `tcp://<ip>:7799`，默认 DHCP | **50 MHz** JTAG 实测：USB **2.91 / 2.95 MB/s**（TCP **2.37 / 2.44 MB/s**）、JTAG 采样 **708 kSa/s** / cJTAG **208 kSa/s**、16 寄存器快照 **403 µs** |
| **Wi-Fi** | ESP32-C6-DevKitC-1 | 2.4 GHz Wi-Fi 6 + TCP 7799 · BLE 配网 | 20 MHz SWD 无线实测 **读 1,028 KiB/s / 写 1,048 KiB/s**，支持定时采样与实时 RTT |

```sh
# USB：自动发现或按序列号选择
probex-cli --probe PXLITE-FB71D740 probe-info

# 以太网 / Wi-Fi：同一 TCP 端口 7799
probex-cli --probe tcp://192.168.10.8:7799 probe-info
```

在 **ProbeX Desktop** 的 Debugger 页面可在 USB 与 TCP 模式间切换，并自动扫描本机全部网口识别局域网内的 ProbeX Wi-Fi 与以太网探针；首次使用 Wi-Fi 固件时，先通过 BLE（`PROBEX-XXXXXX`，默认 PoP `probex1234`）完成 2.4 GHz 网络配网，随后即可在串口日志或路由器中查到 IP。

> **安全提示**：ProbeX TCP（7799）目前不提供认证与加密，请仅在可信、隔离的实验局域网中使用，不要将端口转发或暴露到不可信网络。

---

### 协议与接口支持矩阵

| 目标类别 | 支持协议 / 接口 | 核心能力与典型场景 |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` · `APv2` | 内置 7,192 条器件记录、**Keil µVision 5 原生插件**（Live Watch / Logic Analyzer / Event Recorder / RTX / RP2350 ETM 指令跟踪）、CMSIS-Pack / `.flm` / J-Link XML 导入、Flash 软件断点、高速 SEGGER RTT、不停机采样 |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | 多核 / 多 Hart 调试、Flash 软件断点、高速 SEGGER RTT、高达 708 kSa/s 连续采样 |
| **WCH 青稞 (QingKe)** | `单线 SDI` · `两线 RVSWD` | CH32 系列调试与烧录，支持会话内 `SDI → RVSWD` 动态切换 |
| **FPGA 与原始扫描** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | 多厂商 FPGA 位流加载、自定义 TAP 链、独立 FPGA 烧录器与 `openFPGALoader` 适配 |
| **外部存储（免 MCU）** | `SPI Tunnel (JEDEC / SFDP)` | 直连外部 SPI NOR Flash 自动识别、读写校验、QE 位与块保护控制 |
| **日志与测试夹具** | `SEGGER RTT` · `USB CDC UART` · `GPIO` | 双向高速日志、串口终端、引脚控制 / 定时脉冲 / 边沿捕获与 SPI/GPIO 有序联动 |

---

### 实测性能与全栈架构

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/probex-benchmarks.svg" alt="ProbeX 实测吞吐与采样基准" />
      <br /><sub><b>实测 USB V2.0 吞吐</b>：Raw JTAG 3.48 MB/s · SWD 2.32 MB/s · 不停机采样 381k/s · Arm 快照 518 µs</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@d56aaadaafcb9483eadf73a993ae3f2a01a73beb/profile/assets/probex-ecosystem.svg" alt="ProbeX 全栈架构与 AI 协同调试" />
      <br /><sub><b>全栈开放生态</b>：ProbeX Insight · Keil MDK · Host Tools · <code>probex-backend</code> · 可移植固件</sub>
    </td>
  </tr>
</table>

<sub>USB 基准为 30 MHz 参考硬件实测；HPM5E00EVK 支持 50 MHz JTAG（USB 2.95 MB/s、TCP 2.44 MB/s、708 kSa/s），ESP32-C6 Wi-Fi 实测 SWD 读 1,028 / 写 1,048 KiB/s。</sub>

---

### 核心仓库与快速入口

| 仓库 | 定位 | 适合你想做什么 |
| --- | --- | --- |
| [**probex-firmware**](https://github.com/probex-embedded/probex-firmware) | 开源 ProbeX 协议 & 可移植 USB 探针固件 | 为 HSLink Pro / akaLink Lite / HPM53xx EVK / **Raspberry Pi Pico 2** 刷入固件，或移植 C11 核心到自研 MCU |
| [**probex-firmware-esp**](https://github.com/probex-embedded/probex-firmware-esp) | Wi-Fi 探针固件（ESP32-C6） | 无线调试与外设探针（TCP 7799），Wi-Fi SWD 实测 **1,028 / 1,048 KiB/s**，支持定时采样与 RTT |
| [**probex-backend**](https://github.com/probex-embedded/probex-backend) | 共享 Rust / WASM 调试后端 | 13 个分层 Crate 同时支撑 Host Tools 与 Insight：7,192 条 Cortex-M 器件目录、CMSIS-Pack/FLM、APv2、Flash 断点 |
| [**probex-host-tools**](https://github.com/probex-embedded/probex-host-tools) | 跨平台全能上位机套件 | Desktop（USB/TCP + 全网口扫描）、CLI、GDB Server、`probex-mcp`、`probexd` 与独立 **FPGA / SPI NOR** 烧录器 |
| [**probex-insight**](https://github.com/probex-embedded/probex-insight) | 现代化 ELF 调试工作台（Desktop + WebUI） | Arm Cortex-M / RISC-V / WCH 源码调试、SignalWave 200 kHz 波形、RTOS/SystemView、GDB `vFlash`、WebUSB/WASM 与内置 MCP |
| [**probex-keil-plugin**](https://github.com/probex-embedded/probex-keil-plugin) | Keil MDK（µVision 5）原生调试插件 | Windows 安装包、中英文手册与示例：支持 USB / 网络探针的 Cortex-M Flash & RAM 调试、Attach、Live Watch、Logic Analyzer 波形、Event Recorder/RTX 与 RP2350 ETM 指令历史 |

> 以太网探针固件面向 HPM5E00EVK（ENET0 + USB），仓库暂未公开；`probex-keil-plugin` 仓库提供公开文档与例程，Keil 驱动以 Windows 二进制安装包形式分发。

### IDE 与调试烧录工具集成

无需推翻现有工程配置，即可在熟悉的 IDE 及主流开源调试、烧录工具中直接使用 ProbeX V2.0 探针：

- [**ProbeX for Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) — 面向 Windows 32 位 Keil µVision 5 的原生 Arm Cortex-M 调试驱动（无需外部 GDB Server，支持 USB 与多网卡 TCP/IP 扫描、CMSIS DFP/FLM、无损 Attach、Live Watch、Logic Analyzer 实时变量波形、Event Recorder / RTX Viewer、受支持的 SWO 采集及 RP2350 Core 0 片上 ETM 指令跟踪）
- [**OpenOCD**](https://github.com/probex-embedded/openocd)（`probex-probe` 分支）— 提供 Linux / Windows / macOS 预编译包，接入现有 GDB 工作流调试 Arm、RISC-V 与 WCH 目标
- [**probe-rs**](https://github.com/probex-embedded/probe-rs)（`probex-probe` 分支）— 在 Rust 嵌入式开发与烧录流程中原生识别并使用 ProbeX 探针
- [**openFPGALoader**](https://github.com/probex-embedded/openFPGALoader)（`probex-probe` 分支）— 通过高速 JTAG 加载多厂商 FPGA 位流、烧录 SPI NOR 或对接 Vivado XVC
