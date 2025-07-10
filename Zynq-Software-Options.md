# Zynq Software and Firmware Options

This page summarises the main software and firmware options available for Xilinx Zynq and Zynq UltraScale+ platforms, with links to official resources and concise descriptions of their capabilities.

## 1. Kuiper Linux
- **Description:**
  - Embedded Linux distribution from Analog Devices, based on Raspberry Pi OS, for rapid prototyping and development with ADI hardware. Includes IIO Oscilloscope, libiio, pyadi-iio, GNURadio, and thousands of ADI Linux drivers.
- **Key Features:**
  - Ready-to-use environment for data acquisition, signal processing, and prototyping
  - Graphical and remote visualisation of IIO devices
  - Python and C/C++ scripting support
  - Integrates with GNURadio for SDR and DSP
  - Simplifies setup for ADI reference designs and evaluation boards
- **Official Link:**
  - [Kuiper Linux Wiki](https://wiki.analog.com/resources/tools-software/linux-software/kuiper-linux)

## 2. No-OS (Baremetal)
- **Description:**
  - Lightweight, baremetal drivers and reference projects for ADI hardware. Suitable for resource-constrained or real-time applications where a full OS is not required.
- **Key Features:**
  - Direct, low-latency control of ADI devices
  - Simple C-based APIs for device configuration and data capture
  - Minimal overhead, fast boot, deterministic timing
  - Good for industrial control, data logging, and test equipment
- **Official Link:**
  - [Analog Devices no-OS Platform](https://wiki.analog.com/resources/no-os)

## 3. Linux Drivers (All Platforms)
- **Description:**
  - Comprehensive set of Linux device drivers for ADI products, supporting a wide range of FPGAs and embedded platforms. For use with standard embedded Linux distributions.
- **Key Features:**
  - Kernel-level support for ADI data converters, sensors, RF transceivers, and more
  - Integration with the Industrial I/O (IIO) subsystem
  - Advanced features: DMA, buffering, triggers, sysfs/device tree configuration
  - Compatible with user-space tools (IIO Oscilloscope, libiio, pyadi-iio)
- **Official Link:**
  - [Analog Devices Linux Drivers](https://wiki.analog.com/resources/tools-software/linux-drivers-all)

## 4. FreeRTOS
- **Description:**
  - Lightweight, open-source real-time operating system for embedded devices. Supported on Xilinx Zynq and Zynq UltraScale+ ARM cores.
- **Key Features:**
  - Real-time, deterministic task scheduling
  - Multi-threaded programming with tasks, queues, semaphores, and timers
  - Integrates with Xilinx SDK/Vitis
  - Can be used standalone or in AMP (with Linux or baremetal)
  - Suitable for safety-critical and resource-constrained systems
- **Official Link:**
  - [FreeRTOS Official Site](https://www.freertos.org/)
