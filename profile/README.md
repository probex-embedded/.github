![ProbeX Embedded — One Open Debug Probe over USB, Ethernet and Wi-Fi](https://raw.githubusercontent.com/probex-embedded/.github/main/profile/assets/probex-org-hero.svg)

<h2 align="center">USB、网口、Wi-Fi 三路接入，统一你的整个嵌入式实验台</h2>

<p align="center">
  同一套开源 ProbeX V2.0 调试协议 · 可移植探针固件（USB / 以太网 / Wi-Fi）· 跨平台全能上位机 · 原生 AI 协同（MCP）ELF 调试工作台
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
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>下载上位机套件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>下载探针固件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight"><b>体验 ProbeX Insight</b></a> ·
  <a href="#english"><b>English</b></a>
</p>

---

### 告别桌上堆满单用途调试器

Arm SWD、RISC-V JTAG/cJTAG、WCH 专用线、FPGA 下载器、独立 SPI 烧录器、USB 转串口……**ProbeX 用一套开源 ProbeX V2.0 协议与探针固件将其全部整合，并同时支持 USB、以太网与 Wi-Fi 三条接入通路**；底层高频总线操作卸载到探针固件中执行，带来接近硬件极限的吞吐与低延迟体验。

- **USB、网口、Wi-Fi 三路接入**：USB 线、网线或 Wi-Fi 都能接入同一套 ProbeX V2.0 命令引擎——USB 覆盖 HSLink Pro / akaLink Lite / HPM53xx EVK / ProbeX OB，以太网面向 HPM5E00EVK，Wi-Fi 面向 ESP32-C6。目标侧统一覆盖 Arm、RISC-V、WCH 调试以及独立 SPI NOR、多厂商 FPGA 和 RTT/UART/GPIO 外设（详见下方矩阵），告别来回插拔。
- **固件原生调试原语（Native Debug Primitives），告别单步卡顿**：传统探针每步调试都要来回几十次主机轮询；ProbeX 将高频复合操作下沉为探针原语——`STOP_SNAPSHOT` / `WAIT_STOP_SNAPSHOT` 在停机瞬间一趟抓齐寄存器与栈帧（16 寄存器快照 RISC-V 仅 **584 µs**、Arm SWD **1.66 ms**），`DM_READV` / `DM_WALK` 单次完成多段离散内存读取与多级指针解引用，配合打包原语与 cJTAG OScan1 窗口流水线，让单步调试、变量透视和 AI 现场采集几乎零延迟。
- **硬件级实测高速与不停机采样**：30 MHz 下 Raw JTAG 达 **3.48 MB/s**，Arm SWD 读写达 **2.32 MB/s**，SEGGER RTT 达 **2.01 MB/s**；遇到“一打断点就消失”的幽灵 Bug？固件定时采样在目标全速运行时可达 **381,100 samples/s**（SWD）/ **202,847 samples/s**（RISC-V），4 组离散区域联合采样达 **49,536 sets/s**。
- **原生 AI 协同硬件调试（MCP + 人工安全闸门）**：内置 `probex-mcp`（29 个带安全标注的 MCP 工具）与 `ProbeX Insight` 内置 MCP，无缝接入 **Claude Code、Cursor、Codex、Antigravity**。配合本地守护进程 `probexd`，多工具与 AI 共享同一支探针，高风险操作（供电、擦写、重下载）由桌面端**人工审批并支持一键急停**。
- **现代桌面与开放生态**：自带跨平台免安装套件（Desktop / CLI / GDB Server / 独立 FPGA & SPI 烧录器）及工业级 ELF 工作台 **ProbeX Insight**，同时也维护 **OpenOCD**、**probe-rs** 与 **openFPGALoader** 适配分支，不绑定特定 IDE。

---

### 三种接入通路，同一套 ProbeX V2.0 协议

| 通路 | 参考硬件 | 连接方式 | 说明 |
| --- | --- | --- | --- |
| **USB** | HSLink Pro · akaLink Lite · HPM53xx EVK · ProbeX OB | USB 设备口，ProbeX V2.0 厂商批量传输 | 即插即用、实测吞吐最高；固件维护与升级走 USB |
| **以太网** | HPM5E00EVK（ENET0 千兆网口） | IPv4 TCP `tcp://<ip>:7799`，默认 DHCP | 与 USB 共用同一命令引擎；同一时刻仅允许一个主机接入 |
| **Wi-Fi** | ESP32-C6-DevKitC-1 | 2.4 GHz Wi-Fi 6 + TCP 7799；首次配网走 BLE | 无线部署、mDNS 可选；与以太网同样经 TCP 7799 使用 ProbeX V2.0 协议 |

```sh
# USB：自动发现或按序列号选择
probex-cli --probe PXLITE-FB71D740 probe-info

# 以太网 / Wi-Fi：同一 TCP 端口 7799
probex-cli --probe tcp://192.168.10.8:7799 probe-info
```

在 **ProbeX Desktop** 的 Debugger 页面可在 USB 与 TCP 模式间切换，并可按网段扫描局域网内的 ProbeX 探针；`probex-cli` 通过 `--probe tcp://<ip>:7799` 直接连接。首次使用 Wi-Fi 固件时，先通过 BLE（`PROBEX-XXXXXX`，默认 PoP `probex1234`）完成 2.4 GHz 网络配网，随后即可在串口日志或路由器中查到 IP。

> **安全提示**：ProbeX TCP（7799）目前不提供认证与加密，请仅在可信、隔离的实验局域网中使用，不要将端口转发或暴露到不可信网络。

---

### 协议与接口支持矩阵

| 目标类别 | 支持协议 / 接口 | 核心能力与典型场景 |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` | MCU 烧录与单步调试、CMSIS-Pack / `.flm` 导入、高速 SEGGER RTT、不停机采样 |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | 多核 / 多 Hart 调试、打包原语与 OScan1 窗口流水线、SEGGER RTT、不停机采样 |
| **WCH 青稞 (QingKe)** | `单线 SDI` · `两线 RVSWD` | CH32 系列调试与烧录，支持会话内 `SDI → RVSWD` 动态切换 |
| **FPGA 与原始扫描** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | 多厂商 FPGA 位流加载、自定义 TAP 链、独立 FPGA 烧录器与 `openFPGALoader` 适配 |
| **外部存储（免 MCU）** | `SPI Tunnel (JEDEC / SFDP)` | 直连外部 SPI NOR Flash 自动识别、读写校验、QE 位与块保护控制 |
| **日志与测试夹具** | `SEGGER RTT` · `USB CDC UART` · `GPIO` | 双向高速日志、串口终端、引脚控制 / 定时脉冲 / 边沿捕获与 SPI/GPIO 有序联动 |

---

### 实测性能与全栈架构

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/probex-embedded/.github/main/profile/assets/probex-benchmarks.svg" alt="ProbeX 实测吞吐与采样基准" />
      <br /><sub><b>实测 USB V2.0 吞吐</b>：Raw JTAG 3.48 MB/s · SWD 2.32 MB/s · 不停机采样 381k/s</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/probex-embedded/.github/main/profile/assets/probex-ecosystem.svg" alt="ProbeX 全栈架构与 AI 协同调试" />
      <br /><sub><b>全栈开放生态</b>：ProbeX Insight · Host Tools · AI MCP 人工审批 · 可移植探针固件</sub>
    </td>
  </tr>
</table>

<sub>以上为 USB 链路实测数据；以太网与 Wi-Fi 复用同一命令引擎与 ProbeX V2.0 协议，实际吞吐取决于网络链路与目标接口。</sub>

---

### 核心仓库与快速入口

| 仓库 | 定位 | 适合你想做什么 |
| --- | --- | --- |
| [**probex-firmware**](https://github.com/probex-embedded/probex-firmware) | 开源 ProbeX 协议 & 可移植 USB 探针固件 | 挑选探针（HSLink Pro / akaLink Lite / HPM53xx EVK）、刷入固件，或将 ProbeX 核心移植到自研 MCU |
| [**probex-firmware-esp**](https://github.com/probex-embedded/probex-firmware-esp) | Wi-Fi 探针固件（ESP32-C6） | 为 ESP32-C6 刷入 Wi-Fi 调试与外围探针固件，支持 BLE 配网、TCP 7799 接入与可选 mDNS |
| [**probex-host-tools**](https://github.com/probex-embedded/probex-host-tools) | 跨平台全能上位机套件 | 下载免安装 Desktop、CLI、GDB Server、`probex-mcp`、`probexd`，以及独立 **FPGA / SPI NOR** 烧录器；Desktop 支持 USB / TCP 切换与局域网扫描 |
| [**probex-insight**](https://github.com/probex-embedded/probex-insight) | 现代化开源 ELF 调试工作台 | 源码级优化代码调试、Live Watch、SignalWave 实时波形、RTOS/SystemView、多屏停靠与安全 AI 协同排障 |

> 以太网探针固件面向 HPM5E00EVK（ENET0 + USB），仓库暂未公开。

### 沿用你熟悉的工具链

以下仓库的 `probex-probe` 分支已集成 ProbeX USB V2.0 驱动，可直接融入现有开发与 CI 流程：

- [**OpenOCD**](https://github.com/probex-embedded/openocd) — 接入现有 GDB 工作流调试 Arm、RISC-V 与 WCH 目标
- [**probe-rs**](https://github.com/probex-embedded/probe-rs) — 在 Rust 嵌入式工具链中原生识别并使用 ProbeX 探针
- [**openFPGALoader**](https://github.com/probex-embedded/openFPGALoader) — 通过高速 JTAG 加载多厂商 FPGA 位流、烧录 SPI NOR 或对接 Vivado XVC

---

<h2 id="english">English</h2>

**One open debug probe over USB, Ethernet or Wi-Fi—for your entire embedded bench.**

ProbeX unifies Arm, RISC-V, WCH, FPGA, SPI NOR, and peripheral debugging over a single open ProbeX V2.0 protocol—combining portable probe firmware for USB, Ethernet and Wi-Fi, a cross-platform host suite, and a modern ELF debugging workbench with **AI-native MCP debugging** built in.

- **Three Access Paths: USB, Ethernet & Wi-Fi**: Connect over a USB cable, a network cable or Wi-Fi to the same ProbeX V2.0 command engine—USB on HSLink Pro / akaLink Lite / HPM53xx EVK / ProbeX OB, Ethernet on the HPM5E00EVK, and Wi-Fi on the ESP32-C6. On the target side, all paths cover Arm, RISC-V, WCH debugging plus standalone SPI NOR, multi-vendor FPGAs, and RTT/UART/GPIO peripherals (see the protocol matrix below).
- **Firmware-Native Debug Primitives**: Offload hot debug sequences into the probe—`STOP_SNAPSHOT` / `WAIT_STOP_SNAPSHOT` capture registers and stack context in one exchange (**584 µs** for 16 RISC-V registers, **1.66 ms** on Arm SWD), while `DM_READV`, `DM_WALK`, and packed OScan1 windows slash step, watch, and AI-context latency.
- **Measured Speed & Live Capture**: Up to **3.48 MB/s** raw JTAG scan, **2.32 MB/s** Arm SWD, **1.85 MB/s** RISC-V JTAG, **2.01 MB/s** SEGGER RTT, and **381k samples/s** non-intrusive live memory capture without halting the CPU (**49,536 sets/s** across 4 discontiguous RISC-V regions).
- **AI-Native with Human-in-the-Loop Safety**: Connect Claude Code, Cursor, Codex, or Antigravity via `probex-mcp` (29 safety-annotated tools) or ProbeX Insight's built-in MCP server, with shared lease management (`probexd`) and foreground human approval & emergency stop for high-risk actions.
- **Modern Workbench & Zero Lock-In**: Use the portable host bundle and **ProbeX Insight**, or stay in your favorite IDE via GDB RSP and our upstream **OpenOCD**, **probe-rs**, and **openFPGALoader** branches.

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

### Protocol & Interface Support Matrix

| Target Category | Protocols / Interfaces | Key Capabilities |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` | Flashing & stepping, CMSIS-Pack / `.flm` import, high-speed SEGGER RTT, live capture |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | Multi-core / multi-hart debugging, packed primitives & OScan1 windowing, SEGGER RTT, live capture |
| **WCH QingKe** | `1-wire SDI` · `2-wire RVSWD` | CH32 flashing & debugging with live in-session `SDI → RVSWD` switch |
| **FPGA & Raw Scans** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | Multi-vendor FPGA bitstream loading, custom TAP chains, standalone FPGA programmer & `openFPGALoader` |
| **Standalone Storage** | `SPI Tunnel (JEDEC / SFDP)` | MCU-less external SPI NOR Flash identification, read/write/verify, QE bit & block protection |
| **Logs & Test Fixtures** | `SEGGER RTT` · `USB CDC UART` · `GPIO` | Bidirectional high-speed logs, serial console, pin control / timed pulses / edge capture & ordered SPI+GPIO |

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
