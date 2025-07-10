# FPGA DSP IP Cores and Libraries

This page summarises available digital signal processing (DSP) IP cores and libraries for FPGA development, including both official Xilinx offerings and open-source alternatives.

## 1. Xilinx DSP IP Cores (Vivado IP Catalogue)

Xilinx provides a comprehensive set of DSP IP cores directly in the Vivado IP catalogue. These are highly optimised for Xilinx FPGAs and can be instantiated via the Vivado Block Design or as RTL modules.

**Common Xilinx DSP IP Cores:**
- [**FIR Compiler**](https://docs.xilinx.com/r/en-US/pg149-fir-compiler): Finite Impulse Response (FIR) filters
- [**FFT**](https://docs.xilinx.com/r/en-US/pg109-fft): Fast Fourier Transform
- [**CIC Compiler**](https://docs.xilinx.com/r/en-US/pg140-cic-compiler): Cascaded Integrator-Comb filters
- [**DDS Compiler**](https://docs.xilinx.com/r/en-US/pg141-dds-compiler): Direct Digital Synthesiser
- [**CORDIC**](https://docs.xilinx.com/r/en-US/pg105-cordic): Coordinate Rotation Digital Computer (for trigonometric functions)
- [**DDC/DUC**](https://docs.xilinx.com/r/en-US/pg148-ddc): Digital Down/Up Converter
- [**Basic Maths**](https://docs.xilinx.com/r/en-US/ug953-vivado-7series-libraries/Math-Functions): Multiplier, Adder/Subtracter, MAC, etc.

**Documentation:**
- [Xilinx DSP IP Cores Overview](https://www.xilinx.com/products/intellectual-property/dsp.html)

## 2. Open-Source FPGA DSP Libraries

### Enclustra Universal DSP Library
- Provides VHDL source and Vivado IPI blocks for FIR, CIC, mixers, CORDIC, and more.
- Bit-true software models and reference designs included.
- [Enclustra Universal DSP Library](https://www.enclustra.com/en/products/ip-cores/universal-dsp-library)

### controlpaths/verilog_dsp (GitHub)
- Open-source Verilog modules for DSP, including filters and QAM.
- [controlpaths/verilog_dsp on GitHub](https://github.com/controlpaths/verilog_dsp)

### OpenCores DSP Projects
- Community-driven repository of open-source DSP cores in Verilog/VHDL.
- Includes FIR, IIR, FFT, and other DSP blocks.
- [OpenCores DSP Cores](https://opencores.org/projects?category=dsp)
