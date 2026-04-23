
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

* open UART console and power on MCC board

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

* run reset command in U-Boot to load new BOOT.BIN from QSPI

```
reset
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
sync
mkdir /target ; mount /dev/mmcblk0p1 /target
```

* unload Linux kernel drivers that can cause issues with network download

```
rmmod cfg80211 openvswitch nsh
```

* download Debian rootfs on MCC from deployment server or Git release

```
cd /tmp
wget --limit-rate=20M http://<IP_ADDRESS>/zynqmp-mcc-debian12.tar.gz
```

* unpack Debian rootfs
```
cd /tmp
tar xzfp zynqmp-mcc-debian12.tar.gz --warning=no-timestamp -C /target
```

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

# Appendix

## Boot server setup

A boot server is required in order to make available DHCP/TFTP to MCC board:

These server can be deployed on external PC/server using **dnsmasq** (https://thekelleys.org.uk/dnsmasq/doc.html).

Dnsmasq example configuration file (DHCP and TFTP server):
```
# only operate on eth1
interface=eth1

# no DNS server
port=0

# set default gateway
dhcp-option=3,10.1.1.254

# set default DNS server
dhcp-option=6,10.1.1.254

# activate DHCP server with IP range
dhcp-range=10.1.1.31,10.1.1.35,255.255.0.0,6h

# ignore unknown clients
dhcp-ignore=tag:!known

# set static leases
dhcp-host=net:mcc,80:34:28:28:52:BA,mcc,10.1.1.35,infinite

# enable TFTP server
enable-tftp
tftp-root=/srv/tftp
```
