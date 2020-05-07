This page explains a step wise procedure to setup the GOOSE embedded platform V3 for initial tests.

**Note:** The same steps apply for GOOSE embedded platform V1 and V2 also, the only difference is in the interface connections.   

### Components
1. GOOSE embedded platform **V3**
1. Power supply **12 Volts, 2 Ampere**
1. USB 2.0 cable (Serial control interface)
![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_01_components.jpg)

### Interfaces
![GOOSE_Embedded_V3_interfaces](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_02_interfaces.JPG)

### Power supply connection
* Take care of red dots
![GOOSE_Embedded_V3_power_conn](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_03_power_connector.jpg)

### Serial control cable connection
![GOOSE_Embedded_V3_serial](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_04_ser_ctrl_ifc.jpg)

### Connect other end of USB with Linux PC
![GOOSE_Embedded_V3_ser_ctrl](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_05_ser_ctrl_ifc_with_linux_PC.jpg)

### Plug in Power supply
![GOOSE_Embedded_V3_power_supply](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_06_power_supply.jpg)

### Connect Antenna
![GOOSE_Embedded_V3_antenna](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_07_antenna.jpg)

### Connect Ethernet cable
![GOOSE_Embedded_V3_ethernet](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_09_ethernet.jpg)

### Serial connection with Linux PC
* Use the **picocom** command in Linux to connect with the serial control interface as: ``` picocom -b 115200 /dev/ttyUSB0 ```

  ![GOOSE_Embedded_picocom](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_10_picocom_command_linux_PC.jpg)
   * In this example port **ttyUSB0** is detected by the kernel. Here is a quick method to check which port is detected by the kernel. After plugging in the USB cable, you just issue: ``` dmesg | grep tty ```. This will output the **tty** devices detected by the kernel, in the order that they were detected and with a time stamp.

### Turn ON the receiver
![GOOSE_Embedded_power_on](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_V3_11_power_on.jpg)

### Kernel booting
 1. Kernel booting starts as:
![GOOSE_Embedded_booting_starts](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_13_booting_kernel_start.jpg)

 1. Kernel booting completes as:

![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_14_booting_complete.jpg)

### Login details
 * goose login: **root**
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_15_login_user.jpg)
 * password: **root**
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_16_login_pass_root.jpg)
 * After logged in:
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_17_logged_in.jpg)

### Initial tests to check if everything works fine
 * Enable the antenna power, if the antenna requires. The output is 4.5V DC, max. 80 -100 mA. It is disabled by default. Over-current is indicated by the LED on the front-end board (V603). To enable the power type:
 ``` antenna_power_on ```

* Disable the antenna power, if the antenna is already connected with power or does not require power. To disable the antenna power type:
``` antenna_power_off ```

 * Print the HW/SW version of the platform by typing: ``` print_version ```
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_18_print_version.jpg)

 * Test if GNSS satellites can be acquired by typing: ``` acquire_os -9.58e6 L1 lsb f ```
type ``` acquire_os --help``` for details
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_19_acq_acquire_os.jpg)

 * Acquisition results for GPS L1 with roof antenna, using the above command:
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_20_acquired_os_gps.jpg)

### Receiver output using Graphical User Interface (GUI)
 * If it is desired to see the PVT, sky plot and signal information via Graphical User Interface (GUI) follow the wiki page [[GooseGUI]]

### Safely shutdown the system
 * Type ``` shutdown -h now ``` as:
   * ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_21_safely_shutdown.jpg)

 * Kernal pannic at the end (current problem)
   * ![GOOSE_Embedded_kernel_pannic_shutdown](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_22_kernel_pannic_while_shutdown.jpg)




