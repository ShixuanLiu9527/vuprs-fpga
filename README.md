# VUPRS FPGA

**Vehicle Underbody Positioning and Recognition System · FPGA**

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-2001-00599C.svg?style=flat-square" alt="Verilog" />
  <img src="https://img.shields.io/badge/Vivado-2022-064F8C.svg?style=flat-square" alt="Vivado 2022" />
  <img src="https://img.shields.io/badge/platform-Artix--7%20XC7A100T-lightgrey.svg?style=flat-square" alt="Platform" />
</p>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./docs/README_cn.md">简体中文</a>
</p>

FPGA design of VUPRS. It implements 16-channel acoustic acquisition, pre-delay, time-domain broadband FIR beamforming and the DMA data path, and exchanges data with the RK3568 over PCIe 2.0 XDMA. Part of the [VUPRS](https://github.com/ShixuanLiu9527/vuprs-support) project.

- **ADC acquisition** - AD7606 dual ADC with 16 analog inputs and AXI-Stream output.
- **Hardware beamforming** - pre-delay unit and FIR filter bank for time-domain broadband beamforming.
- **Circular buffer** - AXI-Stream BRAM circular buffer for raw signal readout by the ARM side.
- **High-speed interconnect** - AXI DMA + XDMA for register access and bulk transfers.

## Block Design

<div align="center">
  <img src="./docs/image/fpga_structure.png" alt="FPGA system architecture" style="width:1000px; height:auto;" />
  <br/>
  <em>FPGA system architecture</em>
</div>

<div align="center">
  <img src="./docs/image/block_design.png" alt="Vivado Block Design" style="width:1000px; height:auto;" />
  <br/>
  <em>Vivado Block Design</em>
</div>

[[ View the detailed Block Design ]](./docs/vbd.pdf)

## Address Map

The address map matches `configs/fpga_config.json` on the board-side server.

| Region | Base | Size |
| :--- | :--- | :--- |
| DDR3 (MIG) | `0x0000_0000` | 512 MB |
| FIR coefficient BRAM | `0x2001_0000` | 32 KB |
| SG descriptor BRAM | `0x2002_0000` | 8 KB |
| Circular buffer BRAM | `0x2003_0000` | 16 KB |
| AXI DMA registers | `0x4000_0000` | 64 KB |
| ADC Controller | `0x4001_0000` | 64 KB |
| Circular Buffer | `0x4002_0000` | 64 KB |
| FIR Filter Bank | `0x4003_0000` | 64 KB |
| Pre-delay Unit | `0x4004_0000` | 64 KB |

## Beamforming Chain

<div align="center">
  <img src="./docs/image/fir_filter_bank.png" alt="Time-domain broadband FIR beamforming" style="width:1000px; height:auto;" />
  <br/>
  <em>Time-domain broadband FIR beamforming</em>
</div>

## IP Cores & Manuals

| IP Core | Function | Manual |
| :--- | :--- | :--- |
| AXI-Stream ADC Controller | 16-channel ADC acquisition with AXI-Lite register control | [Programming Manual](./docs/m_adc_controller.md) |
| AXI-Stream BRAM Circular Buffer | Raw signal ring buffer, AXI-Full readout | [Programming Manual](./docs/m_circular_buffer.md) |
| AXI-Stream Beamforming Pre-delay Unit | Time-domain integer-sample pre-delay | [Programming Manual](./docs/m_predelay.md) |
| AXI-Stream FIR Filter Bank | Time-domain broadband FIR beamforming | [Programming Manual](./docs/m_fir.md) |

## Source & Artifacts

- The IP RTL lives in the `rtl/ip` submodule ([vuprs-fpga-ip-hdl](https://github.com/ShixuanLiu9527/vuprs-fpga-ip-hdl.git)); initialize it after cloning:

  ```bash
  git submodule update --init --recursive
  ```

- Prebuilt artifacts are in `mcs/`: `vuprs_mcs.mcs` for SPI Flash programming and `vbd_wrapper.bit` for JTAG debug.

## JTAG

The FT2232 EEPROM configuration tool and its guide are in [`jtag/`](./jtag/README.md); configure the EEPROM before Vivado can identify the board over the TYPE-C JTAG port.

## Repository Layout

| Path | Content |
| :--- | :--- |
| `constrs/` | Pin and timing constraints (`pins.xdc`, `timing.xdc`, `vuprs_ddr3_pinout.ucf`) |
| `docs/` | Block Design PDF, IP manuals and diagrams |
| `jtag/` | FT2232 EEPROM configuration tool for the JTAG interface |
| `mcs/` | Prebuilt `bit` / `MCS` files |
| `rtl/` | Vivado project and IP submodule |

---
_Shixuan Liu 2025_
