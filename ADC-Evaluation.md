# ADC Evaluation

This document evaluates several high-speed ADC (and related DAC) modules from Analog Devices that have existing FPGA HDL support. The focus is on:

* Device specifications
* HDL and FPGA platform compatibility
* Available reference designs and development resources


## 1. AD9680-1250EBZ (Dual ADC)

![](images/ad9680.png)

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

![](images/AD-FMCDAQ2-EBZ_block_diagram.png)
![](images/AD-FMCDAQ2-EBZ_Xilinx_block_diagram.png)

**What the AD-FMCDAQ2-EBZ Project Does:**

* **Data Acquisition System**: Captures real-time data from both AD9680 ADC channels at up to 1.25 GSPS
* **JESD204B Interface Management**: Handles high-speed serial communication, including lane synchronization, clock recovery, and data alignment
* **Dual-Channel Streaming**: Captures and streams data from both ADC channels to the FPGA
* **DMA Data Transfer**: Transfers data to system memory without CPU intervention
* **Real-time Data Processing**: Includes DSP blocks for signal processing and can be extended with custom algorithms
* **PC Software Integration**: Provides drivers and software for real-time data visualisation and analysis on a connected PC
* **Clock Management**: Generates and distributes timing signals for ADC synchronisation
* **Configuration Interface**: SPI interface for programming ADC parameters and operating modes

### FPGA Compatibility

* Xilinx ZC706 (Zynq-7000 SoC)
* Xilinx ZCU102 (Zynq UltraScale+)
* Xilinx KC705 (Kintex-7)
* Supported via FMC (VITA 57.1) connector
* Adaptation required for other boards (e.g. ZedBoard lacks FMC interface and sufficient transceiver count)
* **DAC Compatibility**: The reference design supports both AD9144 and AD9154 DACs interchangeably, with configuration parameters available for both devices in the HDL codebase

### System Requirements

* **Data Rate**: 2.5 GB/s (2 channels × 1.25 GSPS × 14 bits / 8 bits per byte)
* **RAM**: Minimum 8 GB DDR4 for real-time buffering and processing
* **Storage**: 500 GB+ SSD for data logging (1 hour = ~9 TB at full rate)
* **CPU**: Multi-core processor for real-time data processing and visualisation
* **Network**: 10 Gbps Ethernet for real-time data streaming to PC
* **Power**: ~5-10W additional power consumption for ADC operation

### Resources

* [AD9680 Product Page](https://www.analog.com/en/products/ad9680.html)
* [AD9680 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9680.pdf)
* [AD-FMCDAQ2-EBZ User Guide](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz)
* [DAQ2 HDL Reference Design](https://wiki.analog.com/resources/eval/user-guides/ad-fmcdaq2-ebz/reference_hdl)


## 2. AD9208-DUAL-EBZ (Dual ADC – Higher Speed)

![](images/ad9208.png)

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

![](images/ad9208_hdl_ref_design.png)

**What the AD9208-DUAL-EBZ Project Does:**

* **High-Speed Data Capture**: Captures data from both AD9208 channels at up to 3 GSPS per channel with 16 Gbps JESD204B lanes
* **Direct RF Sampling System**: Enables sampling of GHz-range signals (L-band, S-band) without analogue downconversion
* **Digital Downconversion (DDC)**: FPGA-based DDC for channelisation, filtering, and decimation of wideband signals
* **GTY Transceiver Management**: Handles 16 Gbps transceiver configuration and signal integrity requirements
* **Multi-Lane JESD204B**: Manages multiple high-speed serial lanes for data throughput
* **Real-time Spectrum Analysis**: Provides foundation for wideband spectrum monitoring and signal analysis
* **High-Speed DMA Streaming**: Transfers data (up to 6 GB/s total) to system memory
* **Pattern Verification**: Includes test pattern generation and checking for system validation and debugging
* **Advanced Clocking**: Clock management for multi-GHz sampling and timing
* **Configuration and Control**: AXI-Lite interface for programming ADC parameters, DDC settings, and operating modes

### FPGA Compatibility

* Target board: **Xilinx VCU118** (Virtex UltraScale+)
* Requires **FMC+ (VITA 57.4)** interface due to the number of JESD204B lanes
* Must use **GTY** transceivers capable of handling 10–16 Gbps
* Not compatible with older or lower-end boards without modification
* **ZCU102/ZCU104 Incompatibility**: These popular Zynq UltraScale+ boards cannot support AD9208-DUAL-EBZ due to fundamental interface mismatches:
  * **FMC Interface**: ZCU102/ZCU104 only provide FMC HPC (VITA 57.1) connectors, while AD9208-DUAL-EBZ requires FMC+ (VITA 57.4)
  * **Transceiver Limitations**: ZCU102/ZCU104 GTH transceivers limited to 16.3 Gbps (vs required 28.21 Gbps GTY capability)
  * **Lane Count**: Only 8 GTH lanes per FMC vs 24 GTY lanes available on VCU118
  * **Cost-Performance Trade-off**: VCU118's specialised high-speed interface capabilities justify the higher cost for this demanding application

### System Requirements

* **Data Rate**: 6 GB/s (2 channels × 3 GSPS × 14 bits / 8 bits per byte)
* **RAM**: Minimum 16 GB DDR4 for real-time buffering and processing
* **Storage**: 1 TB+ NVMe SSD for data logging (1 hour = ~21.6 TB at full rate)
* **CPU**: High-performance multi-core processor for real-time processing
* **Network**: 25 Gbps+ Ethernet for real-time data streaming to PC
* **Power**: ~10-15W additional power consumption for ADC operation
* **Cooling**: Active cooling required for sustained high-speed operation

### Resources

* [AD9208 Product Page](https://www.analog.com/en/products/ad9208.html)
* [AD9208 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9208.pdf)
* [AD9208-DUAL-EBZ Evaluation Guide](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9208.html)
* [AD9208 HDL Project Wiki](https://wiki.analog.com/resources/eval/user-guides/ad9208_dual_ebz/ad9208_dual_ebz_hdl)


## 3. AD9154-FMC-EBZ (Quad DAC)

![](images/ad9154.png)

### Overview

* The AD9154 is a **quad-channel, 16-bit DAC** capable of **2.4 GSPS** update rate
* Implements **JESD204B TX interface**, typically used for high-performance RF waveform generation
* Ideal for **transmit signal chains** in wireless infrastructure, radar, and instrumentation systems
* Included here for reference as a potential **complementary DAC** to the ADCs above

### Note on Use

* This is a **DAC**, not an ADC
* Included for **completeness in transceiver use cases**
* Pairs well with AD9680 or AD9208 in full duplex systems
* **Compatibility Note**: Analysis of the HDL codebase reveals that the AD9154 and AD9144 share identical JESD204B interface specifications and pin configurations, making them functionally interchangeable in most reference designs. The primary differentiation lies in maximum sample rate performance (2.4 GSPS vs 2.8 GSPS respectively), with both devices supporting equivalent operating modes and lane configurations as documented in the `dac_fmc_ebz` project configuration files.

### HDL Support
![](images/AD-DAC-FMC-EBZ_reference_HDL_design.png)

**What the AD-DAC-FMC-EBZ Project Does:**

* **Signal Generation**: Generates waveforms at up to 2.4 GSPS across all four DAC channels
* **JESD204B TX Interface**: Manages high-speed serial data transmission to the AD9154 DAC with timing
* **Multi-Channel Waveform Generation**: Generates independent waveforms on all four DAC channels
* **Pattern Generation**: Creates test patterns including sine waves, square waves, and arbitrary waveforms
* **Dynamic Waveform Updates**: Allows modification of output signals without stopping the system
* **RF Signal Synthesis**: Generates RF signals for wireless communications, radar, and instrumentation
* **DMA-Based Data Streaming**: Streams waveform datasets from memory to the DAC
* **Precision Clocking**: Provides timing for high-frequency signal generation and synchronisation
* **Configuration and Control**: AXI4 interface for programming DAC parameters, waveform selection, and operating modes
* **Transmitter Chain Foundation**: Serves as foundation for RF transmitter systems when paired with ADCs

### FPGA Compatibility

* Xilinx ZCU102 (UltraScale+)
* Xilinx ZC706 (Zynq-7000 SoC)
* Requires FMC interface and enough TX transceivers

### System Requirements

* **Data Rate**: 4.8 GB/s (4 channels × 2.4 GSPS × 16 bits / 8 bits per byte)
* **RAM**: Minimum 8 GB DDR4 for waveform storage and buffering
* **Storage**: 500 GB+ SSD for waveform library and pattern storage
* **CPU**: Multi-core processor for waveform generation and control
* **Network**: 10 Gbps Ethernet for waveform upload and control
* **Power**: ~8-12W additional power consumption for DAC operation
* **Memory Bandwidth**: High-bandwidth memory for real-time waveform streaming

### Resources

* [AD9154 Product Page](https://www.analog.com/en/products/ad9154.html)
* [AD9154 Evaluation Board Guide](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9154.html)
* [AD-DAC-FMC-EBZ HDL Reference](https://wiki.analog.com/resources/eval/user-guides/ad-dac-fmc-ebz)
* **Technical Note**: For projects originally designed with AD9144 specifications, AD9154 substitution requires minimal configuration changes, primarily adjusting maximum lane rate parameters within the JESD204B interface configuration files.


## 4. Vivado Compilation Requirements

### AD9680 (ZC706/KC705 - 7-Series)
**Compilation Time**: 2-4 hours
**Storage Requirements**:
* Project files: ~5 GB
* Synthesis/Implementation files: ~15 GB
* Total workspace: ~25 GB

**Memory Usage**:
* Synthesis: 4-8 GB RAM
* Implementation: 6-12 GB RAM
* Peak usage during place & route: 8-16 GB RAM

### AD9208 (VCU118 - UltraScale+)
**Compilation Time**: 4-8 hours
**Storage Requirements**:
* Project files: ~8 GB
* Synthesis/Implementation files: ~25 GB
* Total workspace: ~40 GB

**Memory Usage**:
* Synthesis: 8-16 GB RAM
* Implementation: 12-24 GB RAM
* Peak usage during place & route: 16-32 GB RAM

### AD9154 (ZCU102/ZC706 - UltraScale+/7-Series)
**Compilation Time**: 3-6 hours
**Storage Requirements**:
* Project files: ~6 GB
* Synthesis/Implementation files: ~20 GB
* Total workspace: ~30 GB

**Memory Usage**:
* Synthesis: 6-12 GB RAM
* Implementation: 8-16 GB RAM
* Peak usage during place & route: 12-24 GB RAM


## 5. ZedBoard-Compatible ADC/DAC Projects Summary

### ADC Projects Supporting ZedBoard

* **AD9265-FMC** - 16-bit, 125 MSPS ADC
* **AD9467-FMC** - 16-bit, 200/250 MSPS ADC  
* **AD7768-EVB** - 24-bit, 256 kSPS precision ADC (8 channels)
* **AD77681-EVB** - 24-bit, 4 MSPS precision ADC
* **AD777X-FMCZ** - 24-bit precision ADCs (AD7770/AD7771/AD7779)
* **AD4134-FMC** - 24-bit, 1.5 MSPS precision ADC
* **AD408X-FMC-EVB** - 18-bit, 1 MSPS precision ADC (AD4080)
* **AD488X-FMC-EVB** - 18-bit, 1 MSPS precision ADC (AD4880)
* **AD7405-FMC** - Isolated sigma-delta modulators
* **AD469X-EVB** - 16-bit, SAR ADCs (AD4696 family)
* **ADAQ7980-SDZ** - 16-bit, 1 MSPS data acquisition system
* **ADAQ8092-FMC** - 14-bit, 105 MSPS dual ADC
* **ADA4355-FMC** - Programmable gain amplifier with 14-bit ADC
* **PULSAR-ADC** - Various high-precision SAR ADCs
* **AD485X-FMC** - 20-bit, precision SAR ADCs

### DAC Projects Supporting ZedBoard

* **AD35XXR-EVB** - 16-bit, voltage output DACs (AD3552R family)
* **AD5758-SDZ** - 16-bit, current/voltage output DAC
* **AD5766-SDZ** - 16-bit, 16-channel voltage output DAC

### Notable Absences

The high-speed, high-bandwidth ADCs/DACs evaluated in this document (**AD9680, AD9208, AD9154**) do **NOT** support ZedBoard due to:

1. **Lack of high-speed transceivers** - ZedBoard has limited GTX transceivers
2. **No FMC HPC connector** - Only FMC LPC available
3. **JESD204B limitations** - Cannot support high-lane-count, high-speed serial interfaces
4. **Bandwidth constraints** - Insufficient for multi-GSPS data rates
