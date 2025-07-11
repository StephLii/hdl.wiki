# FPGA–ARM Communication in Zynq UltraScale+

This page explains how the FPGA fabric (programmable logic, PL) communicates with the ARM processing system (PS) in Xilinx Zynq UltraScale+ devices, with a focus on embedded Linux and signal visualisation workflows.

## Key Communication Methods

### 1. AXI Interconnects
- **AXI4:** High-throughput, memory-mapped data transfers (e.g., for DMA engines moving data from FPGA to DDR memory).
- **AXI4-Stream:** Streaming data interface (e.g., continuous ADC samples).
- **AXI-Lite:** Low-bandwidth register/control access (e.g., configuration/status registers).

### 2. DMA (Direct Memory Access) Engines
- The FPGA fabric typically uses an **AXI DMA** or **AXI CDMA** core to transfer large blocks of data directly to the ARM’s DDR memory.
- Linux drivers (e.g., Xilinx’s DMA driver) can then access this memory for visualisation or further processing.

### 3. Other Interfaces
- **Interrupts:** FPGA can trigger interrupts to the ARM to signal events (e.g., data ready).
- **GPIO:** For simple control/status signals.
- **High-Performance (HP) and High-Throughput (HT) Ports:** Dedicated ports on the PS for high-speed data transfer between PL and PS.

## Typical Data Flow for Signal Visualisation

![](images/signal_dataflow.drawio.png)

1. **FPGA Fabric (PL):** Captures/processes data (e.g., from ADC).
2. Data is sent via **AXI4-Stream** to a **DMA** engine.
3. **DMA** moves data to **DDR memory** accessible by the ARM (PS).
4. Embedded Linux application (running on ARM) reads data from memory, processes, and visualises it (e.g., with Python, C++, or Qt).

## Resources

- [Zynq UltraScale+ MPSoC DMA (ZDMA) Linux Driver](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842528/Zynqmp+DMA)
  - Official Xilinx wiki page for the Zynq UltraScale+ MPSoC DMA (ZDMA) Linux driver, including features, device tree, and test procedures.

- [Xilinx Soft DMA (AXI DMA, CDMA, VDMA, MCDMA) Linux Driver](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842337/DMA)
  - Covers the Linux driver for Xilinx AXI DMA, CDMA, VDMA, and MCDMA IPs, including device tree, kernel config, and test clients.

- [Linux DMA From User Space](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842418/Linux+DMA+From+User+Space)
  - How to use DMA from user space on Xilinx platforms, including kernel/user space driver design and code examples.
