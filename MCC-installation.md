
# Requirements

- JTAG programmer (e.g. Digilent JTAG-HS3)
- Xilinx xsdb software
- DHCP/TFTP server on external PC (e.g. dnsmasq)

# Getting started

* copy these files from 'release' section in a directory of your PC

```
pmufw.elf
zynqmp_fsbl.elf
system.bit
u-boot-dtb.elf
```

* copy these files from 'release' section on TFTP server base directory in `mcc` subdirectory

```
BOOT.BIN
Image
rootfs.cpio.gz
system.dtb
```

# Network boot 

* modify `pldir` variable of `design/scripts/prog-zynqmp.tcl` script with directory used at previous step

* connect JTAG programmer, UART console with USB cable and SFP on same lan of DHCP/TFTP server

* open UART console and poweron MCC board

* launch XSDB with `prog-zynqmp.tcl` script

```
xsdb scripts/prog-zynqmp.tcl
```

* interrupt U-Boot on UART console

* configure DHCP server with MAC address of SFP using `net list` command. SFP MAC address is
  related to `ethernet@a00c0000` interface.

```
net list
```

* test DHCP IP configuration

```
dhcp
````

* program QSPI flash with BOOT.BIN using TFTP server

```
run flash_bootbin
```

* start network boot

```
run bootnet
```

# 