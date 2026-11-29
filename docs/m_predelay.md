# `AXI-Stream Beamforming Pre-delay Unit` Programming Manual

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./m_predelay_cn.md">简体中文</a>
</p>

## Brief Description of the IP Core

Similar to the pre-delay module of a `Frost` beamformer, this module can perform time-domain integer-period delay.

## Register List

| `Address` | `Name` | `R/W` | `Description` |
| :--- | :--- | :--- | :--- |
| `0x00` | `P_CH1_CH2` | `R/W` | Pre-delay of channel 1 and channel 2 (Pre-delay CH1 & CH2) |
| `0x04` | `P_CH3_CH4` | `R/W` | Pre-delay of channel 3 and channel 4 (Pre-delay CH3 & CH4) |
| `0x08` | `P_CH5_CH6` | `R/W` | Pre-delay of channel 5 and channel 6 (Pre-delay CH5 & CH6) |
| `0x0C` | `P_CH7_CH8` | `R/W` | Pre-delay of channel 7 and channel 8 (Pre-delay CH7 & CH8) |
| `0x10` | `P_CH9_CH10` | `R/W` | Pre-delay of channel 9 and channel 10 (Pre-delay CH9 & CH10) |
| `0x14` | `P_CH11_CH12` | `R/W` | Pre-delay of channel 11 and channel 12 (Pre-delay CH11 & CH12) |
| `0x18` | `P_CH13_CH14` | `R/W` | Pre-delay of channel 13 and channel 14 (Pre-delay CH13 & CH14) |
| `0x1C` | `P_CH15_CH16` | `R/W` | Pre-delay of channel 15 and channel 16 (Pre-delay CH15 & CH16) |
| `0x20` | `FREEZE` | `R/W` | Freeze control register (Freeze) |
| `0x24` | `RST` | `R/W` | Software reset (Reset) |
| `0x28` | `RS` | `R` | Run status register (Run Status) |
| `0x2C` | `MPDLY` | `R` | Maximum pre-delay (Maximum Pre-delay) |

### `P_CH1_CH2` (Pre-delay CH1 & CH2, offset = `00H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH1` | Pre-delay CH1 |
| `[31: 16]` | `P_CH2` | Pre-delay CH2 |

### `P_CH3_CH4` (Pre-delay CH3 & CH4, offset = `04H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH3` | Pre-delay CH3 |
| `[31: 16]` | `P_CH4` | Pre-delay CH4 |

### `P_CH5_CH6` (Pre-delay CH5 & CH6, offset = `08H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH5` | Pre-delay CH5 |
| `[31: 16]` | `P_CH6` | Pre-delay CH6 |

### `P_CH7_CH8` (Pre-delay CH7 & CH8, offset = `0CH`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH7` | Pre-delay CH7 |
| `[31: 16]` | `P_CH8` | Pre-delay CH8 |

### `P_CH9_CH10` (Pre-delay CH9 & CH10, offset = `10H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH9` | Pre-delay CH9 |
| `[31: 16]` | `P_CH10` | Pre-delay CH10 |

### `P_CH11_CH12` (Pre-delay CH11 & CH12, offset = `14H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH11` | Pre-delay CH11 |
| `[31: 16]` | `P_CH12` | Pre-delay CH12 |

### `P_CH13_CH14` (Pre-delay CH13 & CH14, offset = `18H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH13` | Pre-delay CH13 |
| `[31: 16]` | `P_CH14` | Pre-delay CH14 |

### `P_CH15_CH16` (Pre-delay CH15 & CH16, offset = `1CH`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `P_CH15` | Pre-delay CH15 |
| `[31: 16]` | `P_CH16` | Pre-delay CH16 |

### `FREEZE` (Freeze, offset = `20H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `DO_FREEZE` | Freeze control bit:<br/>- `1'b0`: normal operating mode<br/>- `1'b1`: suspend the pre-delay output (allowing configuration updates) |
| `[31: 1]` | - | Reserved |

### `RST` (Reset, offset = `24H`)

A write to this register triggers a reset.  

### `RS` (Run Status, offset = `28H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `FREEZED` | 1: the module is frozen, 0: the module is not frozen |
| `1` | `REFRESHED` | 1: data has been refreshed, 0: data has not been refreshed |
| `[31: 2]` | - | Reserved |

### `MPDLY` (Maximum Pre-delay, offset = `2CH`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[15: 0]` | `MAX_PDLY` | Maximum pre-delay value supported by the hardware (read-only) |
| `[31: 16]` | - | Reserved |

## Operating Procedure

`Step 1`: When `1` is written to `DO_FREEZE`, the module suspends its output; incoming frames continue to be received and buffered.  
`Step 2`: After freezing, the host configures the pre-delay parameters of each channel through the `AXI-Lite` bus.  
`Step 3`: Write `0` to `DO_FREEZE` to release the freeze.  

---
shixuanliu2025
