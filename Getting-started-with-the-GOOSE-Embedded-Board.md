**Setup and test GOOSE single board computer (SBC)**

1. Connect a keyboard via USB 2.0 (x300), a monitor via HDMI (x1003) and a network cable (x600).
1. Provide power to the main power plug in GOOSE board (x100).
 * Connector: Floppy drive power cable on a standard PC power supply
 * Voltage: 12V DC
1. After boot, a promt is shown on the connected monitor: `(goose-arm-rootfs-build)root@goose:~# _`
1. If you want to modify the keyboard layout type `dpkg-reconfigure keyboard-configuration` and select the desired layout. The default layout is German.
1. Network configuration:
 * Get the MAC address with `ifconfig`.
 * Add the MAC address and hostname to your DNS server configuration (not on the SBC).
 * Set the desired hostname in the `/etc/hostname` file. The default hostname is _goose_. Available editors are `vim` and `nano`
 * Reboot the SBC: `reboot`
1. Now, you can connect from another PC to the SBC via SSH: `ssh root@HOSTNAME`. The default password is _root_. It can be changed with the command `passwd`.
1. Check if the FPGA PCIe device is detected. If not reboot.

 ```
(goose-arm-rootfs-build)root@goose:~# lspci
00:00.0 PCI bridge: Device 16c3:abcd (rev 01)
01:00.0 Non-VGA unclassified device: Xilinx Corporation Device 7024
```
1. Check if the symlink to the registers is created. If not call `initctl start fhgpcie`

 ```
(goose-arm-rootfs-build)root@goose:~# ls -l /dev | grep fhgpcie
lrwxrwxrwx 1 root dialout       43 Jan  1  1970 fhgpcie -> /sys/bus/pci/devices/0000:01:00.0/resource0
 ```
1. Informations about the FPGA design can be shown with `print_hw_version`

 ```
(goose-arm-rootfs-build)root@goose:~# print_hw_version
timestamp: 2015-11-29 14:55:04
git revision: FACCB604
proj id: 46EB
jenkins build: 337
 ```
1. Enable/disable antenna power. It is disabled by default.

```
antenna_power_on
antenna_power_off
```





 `read_samples_rec`  #To read the samples from the frontend

 `tst_fft_acq`       #Test the acquisition works

 `taskset -c 1 ogre_console` 
