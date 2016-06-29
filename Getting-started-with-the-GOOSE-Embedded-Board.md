**Setup and test GOOSE single board computer (SBC)**

![GOOSE board](https://github.com/Fraunhofer-IIS/ogre/blob/master/gcbb_v2.png)

Label # | Schematic # | Unit               | Comment 
------- | ----------- | ------------------ | ---------------------------------
1       | X1004       | SBC UARTs          |
2       | N/A         | USB 2.0            | Hub USB 2
3       | X1006       | CAN 1              | Controller SN65HVD232DR
4       | X1002       | GPIOs              | I2C to GPIO
5       | X1001       | SPI of SBC         |
6       | X400        | JTAG FPGA          |
7       | X300        | USB 2.0            | Top: SBC_USB1; Bot: Hub USB 1
8       | X100        | Main Power Plug    |
9       | X600        | Ethernet           |
10      | X101        | Power Supplies     | +5V (up to 1A), +3.3V (up to 1A)
11      | X1005       | UART               | Cypress FX3
12      | X201        | EEPROM disable     | Cypress FX3
13      | X601        | RFFE Interface     | Samtec QSH-060-01-L-D-A-K
14      | X900        | SBC Interface      | MM70-314-310B1-2-R300
15      | X200        | USB 3.0            |
16      | S700        | FPGA Mode Pins     |
17      | V400        | LED                | FPGA Done
18      | V401        | LED                | I2C GPIO 03
19      | V402        | LED                | FPGA LED 00
20      | V407        | LED                | FPGA LED 00
21      | S401        | Push Button        | FPGA Aux Reset Llow active
22      | S500        | Push Button        | SBC Reset low active
23      | S501        | Push Button        | SBC Power Button
24      | S400        | Push Button        | FPGA configuration Reset
25      | V101        | LED                | Main Power ON
26      | V102        | LED                | SBC Power ON
27      | V104        | LED                | Power +3.3V ON
28      | V105        | LED                | Power +5.0V ON
29      | X500        | SD Card Slot       |
30      | X302        | USB 2.0            | SBC USB 0
31      | X1003       | HDMI               |
32      | R116        | CARRIER_PWR_ON     | 0 Ohm Resistor
33      | R501        | Boot select of SBC | Resistors R500, R501 and R502


1. Connect a keyboard via USB 2.0 (15), a monitor via HDMI (31) and a network cable (9).
1. Provide power to the main power plug in GOOSE board (8).
 * Connector: Floppy drive power cable on a standard PC power supply
 * Voltage: 12V DC
 * To use a standard PC power supply without mainboard, connect the ATX pin PC_ON (power on) to ground (see https://en.wikipedia.org/wiki/ATX)
1. After boot, a promt is shown on the connected monitor:

 ```
(goose-arm-rootfs-build)root@goose:~# _
 ```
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
1. Check if the lock LED on the front-end board (V400) is on. If not press the reset button on the front-end board (S400).
1. Enable/disable antenna power (4.5V DC, max. 80mA). It is disabled by default. Overcurrent is indicated by the LED on the front-end board (V603). An external antenna can be connected to the MMCX connector on the front-end board (X602).

 ```
antenna_power_on
antenna_power_off
 ```
1. Check the gain of the front-end with `read_sample_rec`. If it shows no Gaussian distribution, press the reset button on the front-end board (S400). With the _-s_ option the signal can be selected.

 ```
(goose-arm-rootfs-build)root@goose:~# read_sample_rec -s E1
sh: 1: /usr/bin/lsof: not found
finished
-8|o
-7|o
-6|o
-5|o
-4|--o
-3|--------------o
-2|--------------------------------------------o
-1|-------------------------------------------------------------------------------o
 0|-----------------------------------------------------------------------------o
 1|------------------------------------------o
 2|-------------o
 3|-o
 4|o
 5|o
 6|o
 7|o
 ```
 ```
(goose-arm-rootfs-build)root@goose:~# read_sample_rec -s E5
sh: 1: /usr/bin/lsof: not found
finished
-8|o
-7|o
-6|o
-5|o
-4|--o
-3|---------------o
-2|---------------------------------------------o
-1|-------------------------------------------------------------------------------o
 0|------------------------------------------------------------------------------o
 1|-------------------------------------------o
 2|-------------o
 3|--o
 4|o
 5|o
 6|o
 7|o
 ```
1. Test the acquisition with `tst_fft_acq`. GPS 1-32, SBAS 120, 124, 126, Galileo 1-50.

 ```
(goose-arm-rootfs-build)root@goose:~# tst_fft_acq 
sh: 1: /usr/bin/lsof: not found
Acquisition of GPS PRN 1:
                Coarse          Medium          Fine
Success:        1               0               0
Doppler:        1500
Code offset:    628.136
PNR:            45
Runtime (ms):   221             0               0

Acquisition of GPS PRN 2:
                Coarse          Medium          Fine
Success:        0               0               0
Doppler:
Code offset:
PNR:
Runtime (ms):   221             985             445

Acquisition of GPS PRN 3:
                Coarse          Medium          Fine
Success:        1               0               0
Doppler:        3000
Code offset:    577.935
PNR:            40
Runtime (ms):   221             0               0
...
 ```
1. The receiver program is called `ogre_console`. CPU core 1 is reserved for GNSS applications. To bind a process to this core, use `taskset`. The receiver program streams the measurement data to TCP port _8000_.

 ```
taskset -c 1 ogre_console
 ```
1. You can get the data of the receiver on each PC in the local network. On linux machines you can use netcat:

 ```
nc <HOSTNAME> 8000
 ```
1. The output format of the receiver is OGRP. See https://github.com/Fraunhofer-IIS/ogrp.
1. The SBC has two serial connectors (RS232; Baudrate 115200 bps). Access on SBC: ```/dev/ttymxc0``` and ```/dev/ttymxc3```. Schematic (X1004):

![GOOSE board](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_rs232.png)

1. The serial connector RS232 can be operational with support of MAX232 board. MAX232 Board is used to connect the MAX232 circuit to a prototype board. 
 * This circuit is necessary for establishing RS232 communication.
 * Eliminates the Need for a Bipolar ±12V Supply. 
 * Enables Single Supply Operation from +5V Supply. 
 * Schematic (X1004) and X101 for power supply on GCBB.  
Here, the connection is demonstrated between SBC power, RS232 , and Max232 with different color Pins. 

![GOOSE board](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_max_rs232.png)

1. The SBC has one CAN connector (X1006):

![GOOSE board](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_can.png)