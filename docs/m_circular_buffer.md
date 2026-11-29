# `AXI-Stream BRAM Circular Buffer` Programming Manual

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./m_circular_buffer_cn.md">简体中文</a>
</p>

## Brief Description of the IP Core

This `IP` core is a circular buffer for raw data.  
The `IP` core stores data in an external `BRAM`; the `ARM` side accesses this storage device through the `AXI-Full` bus to read the raw signal data of the `16` channels, which will be used to calculate the signal covariance matrix.  

## Register List

| `Address` | `Name` | `R/W` | `Description` |
| :--- | :--- | :--- | :--- |
| `0x00` | `FREEZE` | `R/W` | Freeze control register (Freeze) |
| `0x04` | `RST` | `R/W` | Software reset (Reset) |
| `0x08` | `RS` | `R` | Run status register (Run Status) |
| `0x0C` | `CBP` | `R/W` | Current pointer register (Current BRAM Pointer) |

### `FREEZE` (Freeze, offset = `00H`)

**FREEZE Register**
| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `DO_FREEZE` | 1: freeze, 0: unfreeze |
| `[31: 1]` | - | Reserved |

The value of the `DO_FREEZE` bit determines whether the module is frozen.  

### `RST` (Reset, offset = `04H`)

A write to this register triggers a module reset.  

### `RS` (Run Status, offset = `08H`)

**FREEZE Register**
| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `FREEZED` | 1: the module is frozen, 0: the module is unfrozen |
| `1` | `REFRESHED` | 1: the module has completed data refresh, 0: the module has not completed data refresh |\
| `[31: 2]` | - | Reserved |

### `CBP` (Current BRAM Pointer, offset = `0CH`)

This register records the current data pointer, which always points to the latest data position.  

## Operating Procedure

`Step 1`: When `1` is written to `DO_FREEZE`, the module is frozen, the circular buffer no longer accepts new data from the `AXI-Stream` bus, and the current pointer of the circular buffer is fixed.  
`Step 2`: After freezing, the host reads the data in the `BRAM` and the value of register `CBP` to obtain a complete segment of the signal.  
`Step 3`: After obtaining the complete signal, the host writes `0` to `DO_FREEZE` to release the freeze.  
`Step 4`: After releasing the freeze, the host must reset the module and restart data collection; otherwise the data will be misaligned.  

---
shixuanliu2025
