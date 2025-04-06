
# Requirements

- JTAG programmer (e.g. Digilent JTAG-HS3)
- Xilinx xsdb software
- DHCP/TFTP server on external PC (e.g. dnsmasq)

# Getting started

* copy these files from 'release' section in a directory of your PC

```
bl31.bin
pmufw.elf
zynqmp_fsbl.elf
system.bit
u-boot-dtb.elf
zynqmp-mcc-debian12.tar 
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

# Install Debian Linux on SOM eMMC

* login as root (no password)

* create eMMC partitions

```
umount /dev/mmcblk0p1

sfdisk --delete /dev/mmcblk0
echo ",,83,*" | sfdisk /dev/mmcblk0
umount /dev/mmcblk0p1

mkfs.ext4 -F /dev/mmcblk0p1
mkdir /target ; mount /dev/mmcblk0p1 /target
```

* send Debian rootfs from your PC on MCC

```
(on MCC)
cd /target ; nc -l -p 1234 | tar xfp - --warning=no-timestamp
```

```
(on PC)
dd bs=16M if=zynqmp-mcc-debian12.tar | nc <mcc_ip_address> 1234
```

* when `dd` process outputs transfer statistics interrupt execution with CTRL+C

* umount filesystems
```
cd /
umount /target
```

* reboot
```
reboot
```

# Linux Debian initial setup

* login as root (pw: `pippo123`)

* edit `/etc/network/interfaces.d/br0` and set a static or dynamic IP address for network bridge `br0`

* restart network or reboot