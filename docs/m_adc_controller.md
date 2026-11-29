# `AXI-Stream ADC Controller` Programming Manual

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./m_adc_controller_cn.md">简体中文</a>
</p>

## Brief Description of the IP Core

This `IP` core controls the pin levels of the `ADC` chip to complete system data sampling.  
To control sampling (sampling frequency, number of sampling points, suspend/reset, continuous sampling, etc.), the `ARM` side accesses the registers in the `IP` core through the `AXI-Lite` bus for control purposes.  
The sampled data is transmitted over the `AXI-Stream` bus. The `IP` core samples `16` channels simultaneously on every acquisition and appends a frame header and frame footer, making it easy for downstream modules to distinguish channel positions.  

## Register List

| `Address` | `Name` | `R/W` | `Description` |
| :--- | :--- | :--- | :--- |
| `0x00` | `SCI` | `R/W` | Sampling clock divider (Sampling Clock Increment) |
| `0x04` | `SP` | `R/W` | Number of sampling points (Sampling Points) |
| `0x08` | `SF` | `R/W` | Number of sampling frames (Sampling Frames) |
| `0x0C` | `STR` | `R/W` | Sampling trigger / module ready (Sampling Trigger & Ready) |
| `0x10` | `NGF` | `R` | Number of generated frames (Number of Generated Frames) |
| `0x14` | `ERR` | `R` | Error information (Error Flags of ADC) |
| `0x18` | `RST` | `R/W` | Module software reset (Reset ADC) |
| `0x1C` | `CS` | `R/W` | Continuous sampling control (Continuous Sampling) |

### `SCI` (Sampling Clock Increment, offset = `00H`)

The `ADC` operating clock is input from an external high-precision crystal oscillator and is locked to `50 MHz` in the `FPGA`. The `ADC` sampling trigger clock is obtained by dividing the operating clock; this register sets the division factor. The sampling frequency $f_{sampling}$ and period $T_{sampling}$ relate to the value of register `SCI` as follows:  
  
$$f_{sampling} = \frac{50 \times 10 ^ 6}{2 \times SCI}\ (Hz)$$
$$T_{sampling} = 40 \times SCI\ (ns)$$

### `SP` (Sampling Points, offset = `04H`)
  
The value of this register is the number of sampling points per frame of the `ADC`. To facilitate applications such as the Fourier transform, it is recommended to set this value to a power of `2`.  
  
### `SF` (Sampling Frames, offset = `08H`)
  
The value of this register is the number of sampling frames of the `ADC`. Combined with the value of the `SP` register, the total number of sampling points $N_{sampling}$ is calculated as follows:  
  
$$ N_{sampling} = SP \times SF\ (points)$$
  
Each sampling point produces `16`-bit `ADC` data for `16` channels; therefore, the number of data bytes $C_{sampling}$ corresponding to $N_{sampling}$ is:

$$ C_{sampling} = 32 \times N_{total}\ (bytes)$$
  
### `STR` (Sampling Trigger & Ready, offset = `0CH`)
  
**Any write to this register triggers sampling** (these writes do not actually affect the register, but are captured by internal flip-flops to trigger sampling).  
At the same time, bit `0` of this register indicates whether the previous task has completed:  

**STR Register**
| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `RDY` | `0` = the previous sampling is in progress and new configuration data cannot be written; <br>`1` = the previous sampling has finished; new data can be written and a new round of sampling can be triggered; |
| `[31: 1]` | - | Reserved |
  
### `NGF` (Number of Generated Frames, offset = `10H`)
  
The value of this register indicates the current number of sampling frames and can be used to monitor sampling progress.  
  
### `ERR` (Error Flags of ADC, offset = `14H`)

The value of this register indicates the errors currently encountered; each field of the register represents the error information of a different module:  

**ERR Register**
| Bits | Name | Description |
| :---: | :---: | :--- |
| `[3: 0]` | `ADC_A_ERR` | Hardware error code of `ADC-A` |
| `[7: 4]` | `ADC_B_ERR` | Hardware error code of `ADC-B` |
| `8` | `BOF` | `1` = `AXI-Stream` interface buffer overflow error;<br>`0` = no error |
| `9` | `ERR_POINTER` | `1` = `AXI-Stream` interface buffer pointer error;<br>`0` = no error |
| `[31: 10]` | - | Reserved |

The `ADC` hardware error code types are as follows:  
| Code | Name | Description |
| :---: | :--- | :--- |
| `0000` | No Error | Sampling is normal |
| `0001` | Conversion Timeout | Analog-to-digital conversion timeout |
| `0010` | FIRST_DATA Error Status | Error in the level signal of pin `FIRST_DATA`:<br>`Case 1` not at a high level when reading channel `1`;<br>`Case 2` not at a low level when reading other channels. |
| `0011` | Internal Registers Error | Internal register state error of the `ADC` controller; the system may be subject to extremely strong interference |
| `0100` | Sampling Timeout | The overall sampling process timed out |
| `0101` | Unable to Start Sampling | Unable to start sampling; the `Busy` pin of the `ADC` chip was not automatically pulled high |
| `0110` | Sampling Too Fast | The sampling frequency is set too high to satisfy timed acquisition |

### `RST` (Reset, offset = `18H`)

Any write to this register triggers a reset.  

### `CS` (Continuous Sampling, offset = `1CH`)

This register controls continuous sampling. The register is described as follows:  
  
**CS Register**
| Bits | Name | Description |
| :---: | :---: | :--- |
| `0` | `IS_CS` | `0` = fixed-point sampling; <br>`1` = continuous sampling; |
| `[31: 1]` | - | Reserved |

When `IS_CS` is `1'b1`, registers `SP` and `SF` are disabled, and the sampling frequency only needs to be set through the `SCI` register.  

## Sampling Procedure

For each sampling operation, operate the registers strictly in the following order:  
  
`Step 1`: (Wait for the previous sampling to complete, or apply a software reset) read the `STR` register and wait for `STR[0]` to be set by hardware;  
`Step 2`: Write the correct division factor to the `SCI` register;  
`Step 3`: If needed, write the desired number of sampling points to the `SP` register;  
`Step 4`: If needed, write the desired number of sampling frames to the `SF` register;  
`Step 5`: If needed, configure bit `0` of the `CS` register to enable continuous sampling; in this case the operations in `Step 3` & `Step 4` are invalid;  
`Step 5`: Write any value to the `STR` register to start sampling;  
`Step 6`: (Wait for this sampling to complete) if needed, read the `STR` register and wait for `STR[0]` to be set by hardware;  

## About the Data Frame Header and Frame Footer

The frame header and frame footer are `32` bytes each. Please set the desired frame header and frame footer in the `IP` core configuration interface:  

<img src="../docs/image/adc_ip.png" alt="adc_ip" style="width:600px; height:auto;" />

---
shixuanliu2025
