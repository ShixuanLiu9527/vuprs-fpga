# `AXI-Stream FIR Filter Bank` Programming Manual

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./m_fir_cn.md">简体中文</a>
</p>

## Brief Description of the IP Core

This system uses the `FIR` filter bank of this `IP` core to perform time-domain broadband acoustic beamforming.  
The filter coefficients are stored in an external `BRAM` and can be read and written through the `AXI-Full` bus.  

## Register List

| `Address` | `Name` | `R/W` | `Description` |
| :---: | :---: | :---: | :--- |
| `0x00` | `RST` | `R/W` | Software reset register (Reset) |
| `0x04` | `UPDATE_FLEN` | `R/W` | FIR length update register (Update FIR Length) |
| `0x08` | `UPDATE_FCOEF` | `R/W` | FIR coefficient update register (Update FIR Coefficient) |
| `0x0C` | `FIR_LEN` | `R/W` | FIR length configuration register (FIR Length) |
| `0x10` | `FIR_COEF_SCALE` | `R/W` | FIR coefficient scale register (FIR Coefficient Scale) |
| `0x14` | `RSC` | `R/W` | Run status control register (Run Status Control) |
| `0x18` | `RS` | `R` | Run status register (Run Status) |
| `0x1C` | `MAX_FLEN` | `R` | Maximum FIR length register (Maximum FIR Length) |

### `RST` (Reset, offset = `00H`)

A write to this register triggers a reset.  

### `UPDATE_FLEN` (Update FIR Length, offset = `04H`)

A write to this register triggers the `length update` and `coefficient update` of the filter bank.  

### `UPDATE_FCOEF` (Update FIR Coefficient, offset = `08H`)

A write to this register updates the coefficients and scale factor of the filter bank.  

### `FIR_LEN` (FIR Length, offset = `0CH`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[31: 0]` | `FIR_LENGTH` | FIR filter length value |

### `FIR_COEF_SCALE` (FIR Coefficient Scale, offset = `10H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[31: 0]` | `COEF_SCALE` | FIR coefficient scale factor value (Q16.16 fixed-point number) |

### `RSC` (Run Status Control, offset = `14H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `RUN_EN` | Run enable control bit:<br/>- `1'b0`: stop running<br/>- `1'b1`: enable running |
| `[31: 1]` | - | Reserved |

### `RS` (Run Status, offset = `18H`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `REFRESHED` | Refresh status indicator:<br/>- `1'b0`: not refreshed<br/>- `1'b1`: refreshed |
| `1` | `LEN_UPDATED` | FIR length update status indicator:<br/>- `1'b0`: length not updated<br/>- `1'b1`: length updated |
| `2` | `COEF_UPDATED` | FIR coefficient update status indicator:<br/>- `1'b0`: coefficient not updated<br/>- `1'b1`: coefficient updated |
| `[10: 3]` | `UPDATE_COEF_COUNT` | Coefficient update counter, incremented on every write to `UPDATE_FLEN` or `UPDATE_FCOEF` |
| `[31: 11]` | - | Reserved |

### `MAX_FLEN` (Maximum FIR Length, offset = `1CH`)

| Bits | Name | Description |
| :---: | :---: | :--- |
| `[31: 0]` | `MAXIMUM_FILTER_LENGTH` | Maximum FIR filter length supported by the hardware (read-only) |

## Operating Procedure

`Step 1`: Write the new filter coefficients into the `BRAM` attached to the module.  
`Step 2`: If needed, write the new filter length into `FIR_LEN`.  
`Step 3`: Trigger a length update by writing to register `UPDATE_FLEN`.  

---
shixuanliu2025
