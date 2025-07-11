# System Architecture

This page provides a comprehensive block diagram overview of the FPGA-based SDR system architecture, showing the signal flow from RF capture to data visualization.

## Overall System Architecture

![](images/overall_system_architecture.drawio.png)

## Detailed FPGA Internal Architecture

### Programmable Logic (PL) - FPGA Fabric

![](images/pl_fpga_fabric_architecture.drawio.png)

### Processing System (PS) - ARM Cores

![](images/ps_arm_cores_architecture.drawio.png)

## Signal Processing Pipeline

### 1. RF Signal Capture
- **Input:** Analog RF signals from antenna
- **Frontend:** LNA, mixers, filters
- **ADC:** High-speed digitization

### 2. FPGA Processing (Real-time)
- **Buffering:** Input data buffering and clock domain crossing
- **Filtering:** FIR filters for anti-aliasing and channel selection
- **Decimation:** Sample rate reduction for bandwidth optimization
- **FFT:** Frequency domain analysis and spectral processing
- **Custom DSP:** Application-specific processing algorithms

### 3. Data Transfer
- **AXI4-Stream:** High-throughput streaming interface
- **DMA:** Direct memory access for efficient data movement
- **DDR Memory:** Shared memory between PL and PS

### 4. Host Processing & Visualization
- **Linux Drivers:** Kernel-space DMA and device drivers
- **User Applications:** Python, GNU Radio, or custom C++ applications
- **Visualization:** Real-time plotting, spectrograms, constellation diagrams
