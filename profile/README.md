![ProbeX](https://raw.githubusercontent.com/probex-embedded/probex-firmware/main/firmware/docs/figures/probex-header.svg)

<p align="center">
  <a href="https://github.com/probex-embedded/probex-host-tools/releases"><b>下载上位机</b></a> ·
  <a href="https://github.com/probex-embedded/probex-firmware/releases"><b>下载固件</b></a> ·
  <a href="https://github.com/probex-embedded/probex-insight">ProbeX Insight</a> ·
  <a href="#english">English</a>
</p>

## 用一支 USB 探针调试 Arm、RISC-V 和 WCH

ProbeX 是一套开源嵌入式调试与烧录工具，包含 USB 协议、探针固件和跨平台上位机。你可以用 ProbeX Desktop 烧录第一版固件，接入 GDB 单步调试，再用命令行把同样的烧录和验证步骤写进自动化测试。

遇到一打断点就消失的问题？试试让探针在目标运行时定时采样内存，配合 RTT 或串口日志，观察故障前后哪些变量发生了变化。

### 从你的任务开始

| 我想做什么 | 从哪里开始 |
| --- | --- |
| 选择探针、确认接线或移植固件 | [ProbeX Firmware](https://github.com/probex-embedded/probex-firmware) 提供板卡说明、USB 协议和可移植的 C11 固件。 |
| 烧录 MCU、查看寄存器或运行自动化测试 | [ProbeX Host Tools](https://github.com/probex-embedded/probex-host-tools) 提供 Windows、macOS 和 Linux 版 Desktop、CLI、GDB Server 和 MCP 服务。 |
| 结合 ELF 符号分析程序，或让 AI 助手参与调试 | [ProbeX Insight](https://github.com/probex-embedded/probex-insight) 提供集成 MCP 的图形化 ELF 调试工作台。 |
| 下载 FPGA 位流或烧录外部 SPI NOR | [上位机工具包](https://github.com/probex-embedded/probex-host-tools/releases) 包含独立的 FPGA 和 SPI 烧录器。请先确认探针板卡支持所需接口。 |

### 已经在用其他工具？

以下仓库的 `probex-probe` 分支提供 ProbeX 适配，可沿用现有工作流。

- [OpenOCD](https://github.com/probex-embedded/openocd) 通过 GDB 调试 Arm、RISC-V 和 WCH 目标。
- [probe-rs](https://github.com/probex-embedded/probe-rs) 在 Rust 工具链中识别探针并连接 Arm 或 RISC-V 目标。
- [openFPGALoader](https://github.com/probex-embedded/openFPGALoader) 通过 JTAG 加载位流、写入 SPI NOR 或连接 Vivado XVC。

## English

**ProbeX is an open-source USB debug and programming platform for Arm, RISC-V and WCH targets.** Flash a board in Desktop, step through code with GDB, then automate programming and verification with the CLI. For faults that disappear at a breakpoint, sample memory while the target runs and compare variable changes with RTT or UART logs.

- [ProbeX Firmware](https://github.com/probex-embedded/probex-firmware) covers board selection, wiring, the USB protocol and portable C11 firmware. Check board support before using SPI or FPGA programming.
- [Download Host Tools](https://github.com/probex-embedded/probex-host-tools/releases) for Windows, macOS or Linux. The bundle includes Desktop, CLI, GDB and MCP servers, and standalone FPGA and SPI programmers.
- [ProbeX Insight](https://github.com/probex-embedded/probex-insight) brings ELF symbols and MCP-based AI assistance into a graphical debugging workspace.

The `probex-probe` branches of [OpenOCD](https://github.com/probex-embedded/openocd), [probe-rs](https://github.com/probex-embedded/probe-rs) and [openFPGALoader](https://github.com/probex-embedded/openFPGALoader) integrate ProbeX with existing development tools.
