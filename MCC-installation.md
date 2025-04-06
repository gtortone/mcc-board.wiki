
# Requirements

- JTAG programmer (e.g. Digilent JTAG-HS3)
- Xilinx xsdb software

# Getting started

* copy these files from 'release' section in a directory

```
pmufw.elf
zynqmp_fsbl.elf
system.bit
u-boot-dtb.elf
```

* modify `pldir` variable of `design/scripts/prog-zynqmp.tcl` script with directory used at previous step

* connect JTAG programmer and UART console with USB cable

* open UART console

* power on MCC board

* launch XSDB with `prog-zynqmp.tcl` script

```
xsdb scripts/prog-zynqmp.tcl
```

* on console interrupt U-Boot and start network boot

```
run bootnet
```