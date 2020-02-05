**GOOSE FPGA can either be normally programmed or flash programmed, this page explains both of them**

## GOOSE FPGA normal programming (.bit file is required)

The FPGA can be configured using the JTAG cable and the Xilinx impact software or the xc3sprog tool. Below are the methods to program the FPGA:

### Using vivado:
  * **Vivado Installation**:
   1. Download and install latest Vivado Lab Edition:
   1. https://www.xilinx.com/support/download.html
   1. execute ``` xsetup``` 
   1. Install cable drivers for Linux
   1. ``` cd /opt/Xilinx/Vivado_Lab/2017.3/data/xicom/cable_drivers/lin64/install_script/install_drivers``` 
   1. ``` sudo ./install_drivers```

  * **FPGA Configuration:**
   1. After installing ``` vivado_lab```  
   1. In console search path for vivado_lab under ``` /opt/Xilinx/Vivado_Lab/2015.x/bin/vivado_lab => run ./vivado_lab ``` 
    (version 2017 cannot load a second time, which is necessary for GCBB_V1)
   1. If Vivado is not installed on this PC but on another one near by:
    connect the USB of the Xilinx cable to that other PC and run from there
   1. Open ``` vivado_lab -> Open HW Manager -> Open Target -> AutoConnect``` 
   1. If one unknown device shows up: ``` rightMouse -> CloseTarget``` 
   1. OtherDevice: ``` rightMouse -> OpenTarget``` 
   1. ``` Program Device``` , select device
   1. Select Biststream file 
   1. Click ``` Program``` 
   1. Reboot the system (i.e. ``` sudo reboot``` 
   1. Check with ``` lspci```  if the FPGA system is recognized; the following line should be there: ``` 03:00.0 Non-VGA unclassified device: Xilinx Corporation Device 7024``` . If not repeat from step 1.
If HW is v1, it may need a second load.

  * **Further checks:**
   1. ``` print_hw_version``` 
   1. ``` read_sample_rec``` 
   1. ``` ogre_console --gps-l1``` 

### Using Impact:
 1. open ``` Impact``` 
 1. close popup windows
 1. click on ``` Boundary scan```
 1. click on ``` Initialize chain``` 
 1. a popup windows open; click ``` OK```  and select ``` bitfile``` 
 1. click ``` Program``` 
 1. reboot the system (i.e. ``` sudo reboot ``` 
 1. check with ``` lspci```  if the FPGA system is recognized; the following line should be there: ``` 03:00.0 Non-VGA unclassified device: Xilinx Corporation Device 7024```. If not repeat from step 1.
 1. the baseband system can be accessed from console with ``` cast_pcie_console```  command and from LST tests using the remote test support.

### Using xc3sprog:
  * Use ```xpc```  See also http://xc3sprog.sourceforge.net/
    * Connect Xilinx USB Programmer and type ``` /usr/local/bin/xc3sprog -c xpc -v <filename.bit> ```
  * Use ```ftdi``` Trenz XMOD FTDI JTAG Adapter
    * For further details, see https://wiki.trenz-electronic.de/display/PD/TE0790+Resources
    * Connect USBcable having ftdi chip and type ``` /usr/local/bin/xc3sprog -c ftdi -v <filename.bit> ``` 

## GOOSE FPGA flash programming (.mcs file is required)

_Note: On v1 HW the flash CANNOT be programmed!_

### Using Impact:
  * In order to program the FPGA Flash memory (this allows to automatic program the FPGA fabric at each system boot) it is recommended to use Xilinx Impact (from Vivado LabTools). Aversion of Vivado Labtools compatible with the one used for Vivado flow is needed. Currently Vivado 2015.2 is used. For the FLASH programming follow these steps:
 1. open ``` Impact``` 
 1. close popup windows
 1. click on ``` Boundary scan``` 
 1. click on ``` Initialize chain``` 
 1. close popup window
 1. go to the main window and click with the right mouse button on the small rectangle on top of the FPGA device ``` ("SPI/BPI?") ``` 
 1. select ``` Add SPI/BPI Flash...``` 
 1. select ``` *.mcs```  file.
 1. a new popup windows open ``` Select attached BPI/SPI Flash ``` 
 1. choose from the cascade menu ``` "SPI PROM" => "N25Q256" => "4" => OK ``` 
 1. click again on the rectangle on top of the FPGA device (it should be green now); right mouse button then ``` "Program" => OK``` 
 1. programming can take up to 1 hour
 1. if failed because the DONE pin didn't go high, it can be that the boot from Flash is not enabled => in that case, set the correct switch option on the GCBB board (see board manual), then reboot the board again (no reprogramming needed!)

### Using Vivado:
 1. connect the programmer:                                                                                                                                                           
    * PC via USB                                                                                                                                                                                                                                   
 1. open vivado_lab, in Linux: ``` /opt/Xilinx/Vivado_Lab/2017.3/bin/vivado_lab```  and program the flash                                                                                       
 1. Open ``` Hardware Manager```                                                                                                                                                            
 1. open ``` target```                                                                                                                                                                      
 1. ``` Auto Connect```                                                                                                                                                                     
 1. Right click on device ``` xc7410t_0```                                                                                                                                                
 1. ``` Add Configuration Memory Device ...```                                                                                                                                              
 1. Select ``` mt25qu256-spi-x1_x2_x4 (Micron, 256, spi, x1_x2_x4)```                                                                                                                      
 1. Select ``` Ok```                                                                                                                                                                               
 1. "Do you want to program the configuration memory now?" -> ``` Ok ```                                                                                                                    
 1. Select Configuration file ``` baseband...mcs```                                                                                                                               
 1. ``` Ok``` 
 1. Reboot the GOOSE board                                                                                                                                                            
 1. Check the FPGA version with ``` print_hw_version``` 

### Flash program the FPGA using ```fhgpcie_fprog``` script.
 1. Go do the directory where the ```_____file_baseband_____.mcs``` file is saved.
 1. Type ```fhgpcie_fprog p _____file_baseband_____.mcs``` 
 1. You should see the message ``` Flash and .mcs contents are the same!```  in the console.
 1. If it does not work the first time you will get this error:
 1. ``` Comparing two dumps - failed!``` 
 1. Try again with ```fhgpcie_fprog p _____file_baseband_____.mcs```
 1. On second attempt you should see the message ``` Flash and .mcs contents are the same!```  in the console.
 1. After programming, type ```reboot```

## Initial tests to check if everything works fine after FPGA programming.
 * Print the HW/SW version of the platform by typing: ```print_version```  
 ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_18_print_version.jpg)
 * Valid HW and SW versions should be seen. as shown in the baove figure. If not, turn off SBC safely type ```shutdown -h now ``` and start it again.

 * Test if GNSS satellites can be acquired by typing: ```acquire_os -9.58e6 L1 lsb f ``` type ``` acquire_os --help``` for details
 ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_19_acq_acquire_os.jpg)

 * Acquisition results for GPS L1 with roof antenna, using the above command:
![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_20_acquired_os_gps.jpg)