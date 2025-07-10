# ADC Evaluation

This document evaluates several high-speed ADC (and related DAC) modules from Analog Devices that have existing FPGA HDL support. The focus is on:

* Device specifications
* HDL and FPGA platform compatibility
* Available reference designs and development resources


## 1. AD9680-1250EBZ (Dual ADC)

### Overview

* The AD9680 is a **dual-channel, 14-bit ADC** capable of sampling up to **1.25 GSPS per channel**
* Designed for **wideband analogue signal acquisition**, such as radar, communications, and test systems
* Uses **JESD204B Subclass 1** high-speed serial output, supporting deterministic latency and multichip sync
* Commonly used in combination with the **AD9144 DAC** on the AD-FMCDAQ2-EBZ board for full transceiver prototyping

### Key Specifications

* Resolution: 14 bits
* Interface: JESD204B (Subclass 1)
* Analogue Input Bandwidth: \~2 GHz (full power bandwidth)
* Power Consumption: \~1.65 W per channel at 1 GSPS
* Supports interleaving and digital downsampling options

### HDL Support

* Full HDL reference design available via the **AD-FMCDAQ2-EBZ** project in the Analog Devices GitHub
* HDL includes JESD204 RX interface IP, clocking, synchronisation logic, and DMA
* Reference design provides a working **Zynq/FPGA capture chain**, which can be extended with DSP blocks (e.g. FFT)

### FPGA Compatibility

* Xilinx ZC706 (Zynq-7000 SoC)
* Xilinx KC705 (Kintex-7)
* Supported via FMC (VITA 57.1) connector
* Adaptation required for other boards (e.g. ZedBoard lacks FMC interface and sufficient transceiver count)

### Resources

* [AD9680 Product Page](https://www.analog.com/en/products/ad9680.html)
* [AD9680 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9680.pdf)
* [AD-FMCDAQ2-EBZ User Guide](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz)
* [DAQ2 HDL Reference Design](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz/reference_hdl)


## 2. AD9208-DUAL-EBZ (Dual ADC – Higher Speed)

### Overview

* The AD9208 is a **dual, 14-bit ADC** capable of **sampling up to 3 GSPS** per channel
* Suited for **direct RF sampling** of wideband signals without an analogue downconversion stage
* Features **JESD204B Subclass 1** output with up to **16 Gbps** per lane
* Supports programmable **digital downconversion (DDC)** for channelisation and decimation
* Enables GHz-level Nyquist zones and is common in comms, defence, and spectrum monitoring

### Key Specifications

* Resolution: 14 bits
* Interface: JESD204B (Subclass 1)
* Lane rate: up to 16 Gbps
* Analogue Input Bandwidth: \~9 GHz (-3 dB), ideal for L- and S-band
* Power: \~1.65 W per channel at full rate

### HDL Support

* HDL reference design available for the **AD9208-DUAL-EBZ** board
* Design includes:

  * JESD204 RX blocks
  * Transceiver configuration
  * AXI-Lite interface for SPI configuration
  * Streaming output (DMA)
* Test data capture and pattern checking supported

### FPGA Compatibility

* Target board: **Xilinx VCU118** (Virtex UltraScale+)
* Requires **FMC+ (VITA 57.4)** interface due to the number of JESD204B lanes
* Must use **GTY** transceivers capable of handling 10–16 Gbps
* Not compatible with older or lower-end boards without modification

### Resources

* [AD9208 Product Page](https://www.analog.com/en/products/ad9208.html)
* [AD9208 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9208.pdf)
* [AD9208-DUAL-EBZ Evaluation Guide](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9208.html)
* [AD9208 HDL Project Wiki](https://wiki.analog.com/resources/eval/user-guides/ad9208_dual_ebz/ad9208_dual_ebz_hdl)


## 3. AD9154-FMC-EBZ (Quad DAC)

### Overview

* The AD9154 is a **quad-channel, 16-bit DAC** capable of **2.4 GSPS** update rate
* Implements **JESD204B TX interface**, typically used for high-performance RF waveform generation
* Ideal for **transmit signal chains** in wireless infrastructure, radar, and instrumentation systems
* Included here for reference as a potential **complementary DAC** to the ADCs above

### Note on Use

* This is a **DAC**, not an ADC
* Included for **completeness in transceiver use cases**
* Pairs well with AD9680 or AD9208 in full duplex systems

### HDL Support

* Supported in the **AD-DAC-FMC-EBZ** HDL project
* Includes:

  * JESD204B TX interface
  * Pattern generation
  * AXI4 DMA interface
  * Reference clocking setup and initialisation

### FPGA Compatibility

* Xilinx ZCU102 (UltraScale+)
* Xilinx ZC706 (Zynq-7000 SoC)
* Requires FMC interface and enough TX transceivers

### Resources

* [AD9154 Product Page](https://www.analog.com/en/products/ad9154.html)
* [AD9154 Evaluation Board Guide](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9154.html)
* [AD-DAC-FMC-EBZ HDL Reference](https://wiki.analog.com/resources/eval/user-guides/ad-dac-fmc-ebz)
