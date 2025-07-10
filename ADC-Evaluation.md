# ADC Evaluation

This document evaluates several high-speed ADC (and related DAC) modules from Analog Devices that have existing FPGA HDL support, focusing on their specifications, FPGA compatibility, and available reference resources.

## Candidate ADC Modules

### 1. **AD9680-1250EBZ (Dual ADC)**

**Overview**: The AD9680 is a dual-channel, 14-bit analog-to-digital converter capable of sampling rates up to 1.25 GSPS. It uses a JESD204B Subclass 1 high-speed serial interface for data output. The AD9680 is optimised for wide input bandwidth (usable analog input up to \~2 GHz) and high linearity, making it suitable for wideband signal digitisation.

**Key Specifications**:

* **Sampling Rate**: Up to 1.25 GSPS (per channel)
* **Resolution**: 14 bits
* **Interface**: JESD204B (Subclass 1) serial output
* **Input Bandwidth**: \~2 GHz full-power bandwidth (analog input)
* **Power Consumption**: \~1.65 W per channel at 1 GSPS sampling

**HDL Support**: Analog Devices provides an HDL reference design for the AD9680 (as part of the AD-FMCDAQ2-EBZ platform) in their open-source HDL repository. The AD-FMCDAQ2-EBZ evaluation board combines the AD9680 ADC with a high-speed DAC (AD9144), and the reference HDL design supports this board on multiple FPGA carriers. In particular, it has been tested on Xilinx FPGA boards like the ZC706 (Zynq-7000 SoC) and the KC705 (Kintex-7), among others. (Adaptation may be required for other FPGA platforms not in the supported list.)

**Resources**:

* [**Product Page & Datasheet**](https://www.analog.com/en/products/ad9680.html) – *Analog Devices AD9680*: Specifications, device details.
* [**AD-FMCDAQ2-EBZ User Guide**](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz) – Describes the evaluation board featuring AD9680 and its reference design.
* [**ADI HDL Reference Design (DAQ2)**](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz/reference_hdl) – HDL project and documentation for AD9680 (as part of DAQ2), including JESD204B interface cores and example designs for Xilinx/Intel FPGAs.

### 2. **AD9208-DUAL-EBZ (Dual ADC – Higher Speed)**

**Overview**: The AD9208 is a dual-channel, 14-bit ADC with sampling rates up to 3 GSPS. It is designed for direct RF sampling applications, with an extremely wide analog input bandwidth (−3 dB bandwidth of about 9 GHz) to handle input frequencies into the GHz range. The AD9208 uses a JESD204B Subclass 1 interface and integrates digital downconversion blocks, making it well-suited for high-speed communications and radar systems.

**Key Specifications**:

* **Sampling Rate**: Up to 3 GSPS (per channel)
* **Resolution**: 14 bits
* **Interface**: JESD204B (Subclass 1) with lane rates up to 16 Gbps
* **Input Bandwidth**: \~9 GHz analog input full-power bandwidth (−3 dB), allowing direct sampling of signals up to \~5 GHz
* **Power Consumption**: \~1.65 W per channel at 3 GSPS (default conditions)

**HDL Support**: A complete reference design is available for the AD9208-DUAL-EBZ evaluation board, which contains two AD9208 ADCs. This HDL design includes the JESD204B receiver cores and AXI-Lite accessible configuration logic for the ADCs. The reference design has been implemented on FPGA platforms with FMC+ connectors due to the high lane count of JESD204B at 3 GSPS. Notably, it has been tested and validated on the Xilinx VCU118 (Virtex UltraScale+) development board, which provides the required FMC+ (VITA 57.4) interface and high-speed GTY transceivers. (Other FPGA platforms with FMC+ can be used with appropriate adaptation.)

**Resources**:

* [**Product Page & Datasheet** – *Analog Devices AD9208*](https://www.analog.com/en/products/ad9208.html): Full specifications and product details.
* [**AD9208-DUAL-EBZ Wiki & Guide**](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9208.html) – Quick start and reference design information for using the dual AD9208 board with FPGAs (JESD204B link setup, multi-chip sync, etc.).
* [**ADI HDL Repository (AD9208)**](https://wiki.analog.com/resources/eval/user-guides/ad9208_dual_ebz/ad9208_dual_ebz_hdl) – HDL project for AD9208-DUAL-EBZ (targeting VCU118), including JESD204B interface implementation and DMA capture to memory.

### 3. **AD9154-FMC-EBZ (Quad DAC)**

**Overview**: *(**Note**: The original reference to “AD9153” appears to correspond to the **AD9154**, a quad-channel DAC.)* The AD9154 is a quad, 16-bit digital-to-analog converter capable of update rates up to 2.4 GSPS. It is a high-speed TxDAC intended for generating wideband signals, rather than digitising them. The AD9154 supports JESD204B data input and is optimised for direct conversion transmit applications (e.g. broadband signal synthesis).

**Note on Use**: As a DAC, the AD9154 is not used for analog-to-digital conversion; it is included here for completeness in cases where high-speed DAC functionality is also of interest in the system. This device would complement an ADC in a transceiver setup but is not an ADC itself.

**HDL Support**: Analog Devices provides a generic reference design (AD-DAC-FMC-EBZ project) that supports the AD9154-FMC-EBZ and similar high-speed DAC evaluation boards. This design uses the JESD204B transmitter cores to interface with the DAC and has been verified on multiple FPGA carriers (e.g., Xilinx ZCU102, ZC706). The reference HDL allows users to generate test patterns or stream data via DMA to the DAC, facilitating evaluation of the AD9154 on FPGA platforms.

**Resources**:

* [**Product Page & Datasheet** – *Analog Devices AD9154*](https://www.analog.com/en/products/ad9154.html): Device information for the quad 16-bit, 2.4 GSPS DAC.
* [**AD-DAC-FMC-EBZ Reference Design (Wiki)**](https://wiki.analog.com/resources/eval/user-guides/ad-dac-fmc-ebz) – Documentation of the FPGA HDL project supporting AD9154-FMC-EBZ (and related DACs), including example design parameters and supported modes.
* [**AD9154 Evaluation Board User Guide**](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9154.html) – Instructions for hardware setup and software (ACE) usage for the AD9154-FMC-EBZ board (useful for bench evaluation alongside the FPGA reference design).
