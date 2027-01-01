[English](README.md) | **简体中文**

![ProbeX Embedded — Open Debug Probe & Native Toolchain over USB, Ethernet and Wi-Fi](https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/probex-org-hero.svg)

<h2 align="center">USB、网口、Wi-Fi 三路接入，统一你的整个嵌入式实验台</h2>

<p align="center">
  ProbeX V2.0 协议 · 可移植探针固件 · Rust/WASM 后端 · VS Code &amp; Keil 原生插件 · WebUSB · MCP/ACP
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
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>下载上位机套件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>下载探针固件（HPM / RP2350 / RP2040 / MCU-Link PA6 / WCH-LinkE / CH32V317）</b></a> ·
  <a href="https://github.com/probex-embedded/probex-debug-vsc-plugin"><b>VS Code 插件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-keil-plugin/releases"><b>Keil MDK 插件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight/releases"><b>体验 ProbeX Insight</b></a> ·
  <a href="README.md"><b>English</b></a>
</p>

---

### Cortex-M 与 RISC-V 核心能力

| 维度 | Arm Cortex-M | RISC-V |
| --- | --- | --- |
| **协议与链路** | **ADIv5 / ADIv6（APv1 / APv2）**：SWD · JTAG · 多 TAP 链 · `SWDv2 TARGETSEL` · APv1/APv2 核调试/读写/RTT · Armv8-M 分组寄存器 | **Debug Spec v0.13 / v1.0（RV32 / RV64）**：4 线 JTAG · 2 线 cJTAG（OScan1 滑动窗口 + 回执合包）· 多 TAP 链 · 自动 TAP 重同步 · WCH 同会话 `SDI → RVSWD` |
| **探针侧加速** | 单次 32 寄存器批量读（含 FPU / MVE）· 16 寄存器快照 `518 µs` · 批量安装 FPB · 带快照单步 · 原生 DFP 批处理 | 单次往返抓停机现场（寄存器 + 栈预读 + 3 跳指针）· 16 寄存器快照 `403 µs` · CSR 批读写 · Exact 不重放访存 · 原子复位事务 |
| **多核与内存** | 单探针同 SWD 按 AP 附加异构多核（如 M85 + M33）· 独立 ELF / 调用栈 / Watch · 多 Bank 保留擦除 · 纯 RAM ELF 调试 | 单探针多 Hart 同调（独立 ELF / 调用栈 / Watch）· SBA / D-Cache 一致性保护 · RAM / Flash XIP / SDRAM 链接布局 |
| **断点与观察点** | CMSIS-Pack / FLM 烧录 · Flash 软断点（扇区备份/合并写/回读校验 + Thumb 模拟/搬移步过减擦写）· 配对 DWT 观察点 | Flash 软断点（同扇区合并 + 主机推演 / `ProgBuf` 步过减擦写）· 1–4 槽链式触发器（读/写/执行）· 硬件槽满自动补位 |
| **IDE 与诊断** | [**VS Code**](https://github.com/probex-embedded/probex-debug-vsc-plugin) / [**Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) / [**Insight**](https://github.com/probex-embedded/probex-insight)（免 GDB）· 无损 Attach · 381 kSa/s 波形 · Keil 网口/Wi-Fi 与免 SWO 波形（MEM-AP）· HardFault 栈穿透 · 不改固件查 RTOS 任务与栈 · 实时 SystemView · RTT · SWO/ITM 硬件跟踪 · PC 采样 · Keil 片上 ETM 指令跟踪与执行历史回溯 | [**VS Code**](https://github.com/probex-embedded/probex-debug-vsc-plugin) / [**Insight**](https://github.com/probex-embedded/probex-insight)（免 GDB）· 无损 Attach · 最高 708 kSa/s 波形 · 双向 RTT · 不改固件查 RTOS 任务与栈 · 实时 SystemView · 离线 `.probex-dump` 复盘 · HPM SDK 一键 F5 |

**协议与后端共性**：同一套 **ProbeX V2.0** 协议覆盖 USB / 以太网 / Wi-Fi，支持采样间隙交织 RTT/内存与探针硬件时间戳（AG32 FPGA `0.00 ns` 抖动）；共享 [`probex-backend`](https://github.com/probex-embedded/probex-backend)（Rust/WASM）同时驱动桌面端、VS Code 插件与免安装 **WebUSB**，并原生提供受控 **MCP / ACP** 协同调试。

> **60 秒把手头常见开发板变成全能调试器**：从 [Releases](https://github.com/probex-embedded/probex-firmware/releases) 下载 `ProbeX-Pico2-RP2350.uf2` 或 `ProbeX-Pico1-RP2040.uf2`，按住 **BOOTSEL** 插入 **RP2350（Pico 2）或 RP2040（Pico 1）** 拖入 UF2（仅接 3 根线 `GND`、`GP3 → SWDIO`、`GP4 → SWCLK`），或刷入现成的 **NXP MCU-Link Base PA6（`LPC55S69`）**（USB 高速 + 1.2–5 V `VTref` 电平转换 + 9.6 Mbps DMA SWO）即可开箱调试。

---

### 支持的探针硬件一览

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-hslink-pro.jpg" alt="HSLink Pro 高速 USB 探针" />
      <br /><b>HSLink Pro · akaLink Lite/Pro · HPM53xx EVK</b>（USB 高速 HS）
      <br /><sub>全 6 种调试协议 · Raw JTAG <b>3.48 MB/s</b> · SWD <b>2.32 MB/s</b> · 采样 <b>381 kSa/s</b></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-mculink-pa6.jpg" alt="NXP MCU-Link Base PA6 LPC55S69 探针" />
      <br /><b>NXP MCU-Link Base PA6（LPC55S69 双核）</b>（USB 高速 HS）
      <br /><sub>1.2–5 V <code>VTref</code> 电平转换 · SWD <b>2.05 MB/s</b> · <b>326 kSa/s</b> · 9.6M DMA SWO · UF2 升级</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-pico2.jpg" alt="Raspberry Pi Pico 2 RP2350 探针" />
      <br /><b>Raspberry Pi Pico 2（RP2350）</b>（USB 全速 FS · 30 元级入门）
      <br /><sub>BOOTSEL 拖入 UF2 · 全 6 协议 + UART · <b>1.069 MB/s</b> · <b>250 kSa/s</b> 零丢包</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-rp2040.jpg" alt="Raspberry Pi Pico 1 RP2040 探针" />
      <br /><b>Raspberry Pi Pico 1 / RP2040</b>（USB 全速 FS · 20 元级超低门槛）
      <br /><sub>BOOTSEL 拖入 UF2 · 全 6 协议（25 MHz PIO）+ UART · <b>247–285 kSa/s</b> 零丢包</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-ethernet.jpg" alt="HPM5E00EVK 千兆以太网探针" />
      <br /><b>HPM5E00EVK（ENET0 + USB）</b>（千兆以太网）
      <br /><sub><b>50 MHz JTAG</b>：USB <b>2.95 MB/s</b> · TCP <b>2.44 MB/s</b> · <b>708 kSa/s</b> · <b>403 µs</b> 快照</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/board-esp32c6.jpg" alt="ESP32-C6-DevKitC-1 Wi-Fi 6 探针" />
      <br /><b>ESP32-C6-DevKitC-1</b>（Wi-Fi 6 + BLE）
      <br /><sub>Wi-Fi 20 MHz SWD：读 <b>1,028 KiB/s</b> · 写 <b>1,048 KiB/s</b> · 采样 &amp; RTT</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://akizukidenshi.com/img/goods/3/118065.jpg" alt="WCH-LinkE" />
      <br /><b>WCH-LinkE（CH32V305）· CH32V317</b>（USB HS / FS 自动选择）
      <br /><sub>WCH RVSWD 最高 <b>10 MHz</b> · 4 Mbaud CDC 串口 · 固定 3.3 V · WCH-LinkE 保留原厂 IAP · CH32V317 自研 IAP</sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

<sub>此外，<code>probex-firmware</code> 还原生支持板载 <b>ProbeX OB</b>（<code>HPM5100EVKRevB</code>）以及带片上 2K-LUT FPGA 硬件定频采样（<code>0.00 ns</code> 网格抖动）与免 SDK 二进制改脚的 <b>AGM AG32（<code>AG32VF303/VF407/VH407</code>）</b>。</sub>

---

### 三种接入通路，同一套 ProbeX V2.0 协议

| 通路 | 参考硬件 | 连接与升级方式 | 实测性能与说明 |
| --- | --- | --- | --- |
| **USB（高速 HS）** | HSLink Pro · akaLink Lite/Pro · HPM53xx EVK · ProbeX OB | USB HS 批量传输 + TinyUF2 / CherryUF2 | 即插即用；Raw JTAG 达 **3.48 MB/s**、SWD **2.32 MB/s**、采样 **381 kSa/s**，支持 DMA SWO |
| **USB（高速 HS · 宽压电平转换）** | **NXP MCU-Link Base PA6**（`LPC55S69` 双核） | USB HS 批量传输 · J3 初装 `.bin` + 独立 UF2 升级 | 板载 1.2–5 V `VTref` 电平转换；Arm SWD/JTAG（**2.05 MB/s**、**326 kSa/s**）、9.6 Mbps DMA SWO、RISC-V JTAG/cJTAG 与串口 |
| **USB（全速 FS · RP2350 PIO）** | **Raspberry Pi Pico 2（`RP2350`）** | USB FS 12 Mbit/s · 独立 `BOOTSEL` UF2 拖放 | 30 元级入门；全 6 种调试协议 + UART0；30 MHz SWD **1.069 MB/s**，**250 kSa/s** 零丢包采样 |
| **USB（全速 FS · RP2040 PIO）** | **Raspberry Pi Pico 1 / `RP2040`** | USB FS 12 Mbit/s · 独立 `BOOTSEL` UF2 拖放 | 20 元级普及板；全 6 种调试协议（0.1–25 MHz PIO）+ UART0；Core 1 `0x10` **247–285 kSa/s** 零丢包采样 |
| **USB（全速 FS · 片上 FPGA）** | **AGM AG32**（`AG32VF303`/`VF407`/`VH407`，`L48`/`Q32`/`L100`） | USB FS · `<= 256 KiB` 单文件 `.bin`（免 AGM SDK） | RV32 + 2K-LUT 片上 FPGA 16 路排针二进制原地换脚（`ag32_pinmap.py`）；**1.02 MB/s** SWD，**200–300 kSa/s**（**0.00 ns** 硬件网格抖动） |
| **USB（HS / FS · WCH RVSWD）** | **WCH-LinkE（`CH32V305`）· CH32V317** | 有 8 MHz HSE 时协商 HS（可回退 FS），否则为 FS · WCH-LinkE 原厂 IAP / CH32V317 自研 IAP 刷写 `.bin` | RVSWD 最高 10 MHz · 4 Mbaud CDC 串口 · 固定 3.3 V；不支持 Arm / JTAG / cJTAG / nRESET |
| **以太网** | HPM5E00EVK（ENET0 千兆网口） | IPv4 TCP `tcp://<ip>:7799`，默认 DHCP | **50 MHz** JTAG 实测：USB **2.91 / 2.95 MB/s**（TCP **2.37 / 2.44 MB/s**）、JTAG 采样 **708 kSa/s** / cJTAG **208 kSa/s**、16 寄存器快照 **403 µs** |
| **Wi-Fi** | ESP32-C6-DevKitC-1 | 2.4 GHz Wi-Fi 6 + TCP 7799 · BLE 配网 | 20 MHz SWD 无线实测 **读 1,028 KiB/s / 写 1,048 KiB/s**，支持定时采样与实时 RTT |

在 **ProbeX Desktop** 的 Debugger 页面可在 USB 与 TCP 模式间切换并自动扫描本机全部网口发现局域网探针，详见 [probex-host-tools](https://github.com/probex-embedded/probex-host-tools) 与 [probex-firmware-esp](https://github.com/probex-embedded/probex-firmware-esp)。

> **安全提示**：ProbeX TCP（7799）目前不提供认证与加密，请仅在可信、隔离的实验局域网中使用，不要将端口转发或暴露到不可信网络。

---

### 协议与接口支持矩阵

| 目标类别 | 支持协议 / 接口 | 核心能力与典型场景 |
| --- | --- | --- |
| **Arm Cortex-M** | `SWD` · `JTAG` · `APv1/APv2` · `SWO` | 多厂商内置 Flash 算法与 CMSIS-Pack/FLM、**VS Code 与 Keil µVision 5 原生插件**（实时波形 / SystemView / 异构多核 / HardFault 穿透 / EVR / RTX / Keil 片上 ETM 指令跟踪与执行历史回溯）、Flash 软件断点、SEGGER RTT |
| **RISC-V** | `4-wire JTAG` · `2-wire cJTAG (OScan1)` | **VS Code 原生插件**与 **ProbeX Insight** 源码级调试、多核 / 多 Hart、SystemView 实时时间线与 RTOS 任务栈回溯、Flash 软件断点、高速 SEGGER RTT、高达 708 kSa/s 连续采样 |
| **WCH 青稞 (QingKe)** | `单线 SDI` · `两线 RVSWD` | CH32 系列调试与烧录，支持会话内 `SDI → RVSWD` 动态切换 |
| **FPGA 与原始扫描** | `Raw JTAG` · `Raw cJTAG` · `Vivado XVC` | 多厂商 FPGA 位流加载、自定义 TAP 链、独立 FPGA 烧录器与 `openFPGALoader` 适配 |
| **外部存储（免 MCU）** | `SPI Tunnel (JEDEC / SFDP)` | 直连外部 SPI NOR Flash 自动识别、读写校验、QE 位与块保护控制 |
| **日志与测试夹具** | `SEGGER RTT` · `SWO/ITM` · `USB CDC UART` · `GPIO` | 双向高速日志、硬件 SWO 采集、串口终端、引脚控制 / 定时脉冲 / 边沿捕获与 SPI/GPIO 有序联动 |

---

### 实测性能与全栈架构

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/probex-benchmarks.svg" alt="ProbeX 实测吞吐与采样基准" />
      <br /><sub><b>实测 USB V2.0 吞吐</b>：Raw JTAG 3.48 MB/s · SWD 2.32 MB/s · 不停机采样 381k/s · Arm 快照 518 µs</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://cdn.jsdelivr.net/gh/probex-embedded/.github@ecd7176f477c9bf491496c3cc8bb8ec20bfc8017/profile/assets/probex-ecosystem.svg" alt="ProbeX 全栈分层架构与工具集成" />
      <br /><sub><b>全栈开放生态</b>：Insight · VS Code · Keil MDK · Host Tools · <code>probex-backend</code> · 可移植固件</sub>
    </td>
  </tr>
</table>

<sub>USB 基准为 30 MHz 参考硬件实测；HPM5E00EVK 支持 50 MHz JTAG（USB 2.95 MB/s、TCP 2.44 MB/s、708 kSa/s），MCU-Link PA6 实测 2.05 MB/s SWD，AG32 FPGA 提供 0.00 ns 网格抖动硬件定频采样，ESP32-C6 Wi-Fi 实测 SWD 读 1,028 / 写 1,048 KiB/s。</sub>

---

### 核心仓库与快速入口

| 仓库 | 定位 | 适合你想做什么 |
| --- | --- | --- |
| [**probex-firmware**](https://github.com/probex-embedded/probex-firmware) | 开源 ProbeX 协议 & 可移植 USB 探针固件 | 为 HSLink Pro / akaLink Lite & Pro / HPM53xx / **MCU-Link Base PA6** / **RP2350 (Pico 2)** / **RP2040 (Pico 1)** / **AGM AG32** / **WCH-LinkE / CH32V317** 刷入固件，或移植 C11 核心到自研 MCU |
| [**probex-firmware-esp**](https://github.com/probex-embedded/probex-firmware-esp) | Wi-Fi 探针固件（ESP32-C6） | 无线调试与外设探针（TCP 7799），Wi-Fi SWD 实测 **1,028 / 1,048 KiB/s**，支持定时采样与 RTT |
| [**probex-backend**](https://github.com/probex-embedded/probex-backend) | 共享 Rust / WASM 调试后端 | 13 个分层 Crate 同时支撑 Host Tools 与 Insight：多厂商 Flash 烧录、CMSIS-Pack/FLM、APv1/APv2、Flash 软断点与指令步过 |
| [**probex-host-tools**](https://github.com/probex-embedded/probex-host-tools) | 跨平台全能上位机套件 | Desktop（USB/TCP + 全网口扫描 + 交互引脚图）、CLI、GDB Server、`probex-mcp`、`probexd` 与独立 **FPGA / SPI NOR** 烧录器 |
| [**probex-insight**](https://github.com/probex-embedded/probex-insight) | 现代化 ELF 调试工作台（Desktop + WebUI） | Arm Cortex-M / RISC-V / WCH 源码调试、SignalWave 200 kHz 波形、RTOS/SystemView、GDB `vFlash`、WebUSB/WASM 与内置 MCP |
| [**probex-debug-vsc-plugin**](https://github.com/probex-embedded/probex-debug-vsc-plugin) | VS Code 原生调试插件（Windows / Linux / macOS） | 零 GDB 调试 Cortex-M 与 RISC-V：探针定时示波器、被动无损 Attach、RTT、SWO/ITM、SystemView 实时时间线、异构多核与 VS Code LM / ACP 只读 AI 协作 |
| [**probex-keil-plugin**](https://github.com/probex-embedded/probex-keil-plugin) | Keil MDK（µVision 5）原生调试插件 | Windows 安装包、中英文手册与示例：支持 USB / 网络探针的 Cortex-M Flash & RAM 调试、Attach、Live Watch、Logic Analyzer 波形、Event Recorder/RTX、SWO/ITM 硬件跟踪、PC 采样与片上 ETM 指令历史回溯 |

> 以太网探针固件面向 HPM5E00EVK（ENET0 + USB），仓库暂未公开；`probex-keil-plugin` 仓库提供公开文档与例程，Keil 驱动以 Windows 二进制安装包形式分发。

### IDE 与调试烧录工具集成

无需推翻现有工程配置，即可在熟悉的 IDE 及主流开源调试、烧录工具中直接使用 ProbeX V2.0 探针：

- [**ProbeX Debug for VS Code**](https://github.com/probex-embedded/probex-debug-vsc-plugin) — 跨平台（Windows / Linux / macOS）原生 Cortex-M & RISC-V 调试扩展，零 GDB，内置实时波形、RTT/SWO、SystemView 与受控 AI 导出
- [**ProbeX for Keil MDK**](https://github.com/probex-embedded/probex-keil-plugin) — Windows Keil µVision 5 原生 Arm Cortex-M 调试驱动，无需 GDB Server，支持 USB/TCP、Live Watch、Logic Analyzer、EVR/RTX 与片上 ETM 指令跟踪，无需外部专用 Trace 探针即可回溯真实指令执行历史
- [**OpenOCD**](https://github.com/probex-embedded/openocd)（`probex-probe` 分支）— 预编译三端发布包，无缝接入现有 Arm / RISC-V / WCH GDB 工作流
- [**probe-rs**](https://github.com/probex-embedded/probe-rs)（`probex-probe` 分支）— Rust 嵌入式生态原生 ProbeX 驱动与烧录支持
- [**openFPGALoader**](https://github.com/probex-embedded/openFPGALoader)（`probex-probe` 分支）— 高速 JTAG FPGA 比特流下载、SPI NOR 烧录与 Vivado XVC
