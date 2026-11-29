# VUPRS FPGA

**Vehicle Underbody Positioning and Recognition System · FPGA**

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-2001-00599C.svg?style=flat-square" alt="Verilog" />
  <img src="https://img.shields.io/badge/Vivado-2022-064F8C.svg?style=flat-square" alt="Vivado 2022" />
  <img src="https://img.shields.io/badge/platform-Artix--7%20XC7A100T-lightgrey.svg?style=flat-square" alt="Platform" />
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

VUPRS 的 FPGA 工程与逻辑设计, 负责 16 通道声学数据采集, 预延迟, 时域宽带 FIR 波束形成与 DMA 数据通路, 通过 PCIe 2.0 XDMA 与 RK3568 交互. 属于 [VUPRS](https://github.com/ShixuanLiu9527/vuprs) 项目.

- **ADC 采集** - AD7606 双通道 ADC, 16 路模拟输入, AXI-Stream 输出.
- **硬件波束形成** - 预延迟单元与 FIR 滤波器组, 时域宽带波束形成.
- **循环缓冲** - AXI-Stream BRAM 循环缓冲区, 供 ARM 侧读取原始信号.
- **高速互联** - AXI DMA + XDMA, 支持寄存器配置与批量数据传输.

## Block Design

<div align="center">
  <img src="./image/fpga_structure.png" alt="FPGA 系统架构" style="width:1000px; height:auto;" />
  <br/>
  <em>FPGA 系统架构</em>
</div>

<div align="center">
  <img src="./image/block_design.png" alt="Vivado Block Design" style="width:1000px; height:auto;" />
  <br/>
  <em>Vivado Block Design</em>
</div>

[[ 查看 Block Design 详细设计 ]](./vbd.pdf)

## 地址分配

地址分配与服务端 `configs/fpga_config.json` 保持一致.

| 区域 | 基地址 | 大小 |
| :--- | :--- | :--- |
| DDR3 (MIG) | `0x0000_0000` | 512 MB |
| FIR 系数 BRAM | `0x2001_0000` | 32 KB |
| SG 描述符 BRAM | `0x2002_0000` | 16 KB |
| 循环缓冲 BRAM | `0x2003_0000` | 32 KB |
| AXI DMA 寄存器 | `0x4000_0000` | 64 KB |
| ADC Controller | `0x4001_0000` | 64 KB |
| Circular Buffer | `0x4002_0000` | 64 KB |
| FIR Filter Bank | `0x4003_0000` | 64 KB |
| Pre-delay Unit | `0x4004_0000` | 64 KB |

## 波束形成链路

<div align="center">
  <img src="./image/fir_filter_bank.png" alt="时域宽带 FIR 波束形成" style="width:1000px; height:auto;" />
  <br/>
  <em>时域宽带 FIR 波束形成</em>
</div>

## IP 核与手册

| IP 核 | 功能 | 手册 |
| :--- | :--- | :--- |
| AXI-Stream ADC Controller | 16 通道 ADC 采集, AXI-Lite 寄存器控制 | [Programming Manual](./m_adc_controller_cn.md) |
| AXI-Stream BRAM Circular Buffer | 原始信号环形缓冲, AXI-Full 读取 | [Programming Manual](./m_circular_buffer_cn.md) |
| AXI-Stream Beamforming Pre-delay Unit | 时域整数周期预延迟 | [Programming Manual](./m_predelay_cn.md) |
| AXI-Stream FIR Filter Bank | 时域宽带 FIR 波束形成 | [Programming Manual](./m_fir_cn.md) |

## 源码与使用

- IP 核 RTL 位于 `rtl/ip` 子模块 ([vuprs-fpga-ip-hdl](https://github.com/ShixuanLiu9527/vuprs-fpga-ip-hdl.git)), 首次拉取后执行:

  ```bash
  git submodule update --init --recursive
  ```

- 预编译产物位于 `mcs/`: `vuprs_mcs.mcs` 用于 SPI Flash 烧录, `vbd_wrapper.bit` 用于 JTAG 调试.

## JTAG

[`jtag/`](../jtag/README.md) 下为 `FT2232` `EEPROM` 配置工具与烧写说明; 使用 `VIVADO` 通过 `TYPE-C` JTAG 口识别板卡前, 需要先配置 `EEPROM`.

## 仓库结构

| 路径 | 内容 |
| :--- | :--- |
| `constrs/` | 引脚与时序约束 (`pins.xdc`, `timing.xdc`, `vuprs_ddr3_pinout.ucf`) |
| `docs/` | Block Design PDF, IP 手册与设计框图 |
| `jtag/` | JTAG 接口的 FT2232 EEPROM 配置工具 |
| `mcs/` | 预编译 `bit` / `MCS` 文件 |
| `rtl/` | Vivado 工程与 IP 子模块 |

---
shixuanliu2025
