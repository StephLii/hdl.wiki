# Getting Xilinx Tools

* https://www.xilinx.com/support/download.html

At the moment the 100Gb Unified download is the most useful. However this will be discontinued after 2025.1

Make a Container image from this.

Note that CLI installation can be done using:

```
# make a setup install_config, then call the following to install
./xsetup -a XilinxEULA,3rdPartyEULA -b Install -c ~/.Xilinx/install_config.txt
```

Default install dir is `/tools/Xilinx`.

## Enable CI/CD

- commit / edit .gitlab-ci.yml

Note that a dedicated CI runner is set up for the fpga_adc group.

## Current issues

### License Issue

```
ERROR: [Common 17-345] A valid license was not found for feature 'Synthesis' and/or device 'xczu9eg'. Please run the Vivado License Manager for assistance in determining
which features and devices are licensed for your system.
Resolution: Check the status of your licenses in the Vivado License Manager. For debug help search Xilinx Support for "Licensing FAQ". If you are using a license server, verify that the license server is up and running a version of the xilinx daemon that is compatible with the version of Xilinx software that you are using. Note: Vivado 2021.1 and later versions require upgrading your license server tools to the Flex 11.17.2.0 versions. Please confirm with your license admin that the correct version of the license server tools are installed.
```

Currently checking out license issues. For University Program:

- https://account.amd.com/en/forms/registration/aup.html

NOTES:


To be accepted into the AMD University Program please ensure:

    You are a staff member of a university or research institution. Requests from students will be rejected.
    You are using your academic email address. Requests from personal emails will be rejected (e.g. Gmail, Yahoo, Outlook etc).

After approval:

- AUP Secure site is here: https://account.amd.com/en/member/aup.html

### Crash when looking at udev for licence

```
/tools/Xilinx/2025.1/Vivado/lib/lnx64.o/libxv_commonxillic.so(XilReg::Utils::GetHostInfo[abi:cxx11](XilReg::Utils::HostInfoType, bool) const+0x1d0) [0x7f723ce557d0]
/tools/Xilinx/2025.1/Vivado/lib/lnx64.o/libxv_commonxillic.so(XilReg::Utils::GetHostInfoFormatted[abi:cxx11](XilReg::Utils::HostInfoType, bool) const+0x59) [0x7f723ce5c159]
/tools/Xilinx/2025.1/Vivado/lib/lnx64.o/libxv_commonxillic.so(XilReg::Utils::GetHostInfo[abi:cxx11]() const+0x104) [0x7f723ce5c3f4]
/tools/Xilinx/2025.1/Vivado/lib/lnx64.o/
```

This webpage reports this issue and has a workaround:

https://web.archive.org/web/20241109155023/https://community.flexera.com/t5/InstallAnywhere-Forum/Issues-when-running-Xilinx-tools-or-Other-vendor-tools-in-docker/m-p/245821

Use: `LD_PRELOAD=/lib/x86_64-linux-gnu/libudev.so.1`



