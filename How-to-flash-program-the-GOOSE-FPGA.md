###  Flash program the FPGA with a .mcs file.
 * Go do the directory where the ```_____file_baseband_____.mcs``` file is saved.
 * Type ```fhgpcie_fprog p _____file_baseband_____.mcs``` 
 * You should see the message ``` Flash and .mcs contents are the same!```  in the console.
 * If it does not work the first time you will get this error:
 * ``` Comparing two dumps - failed!``` 
 * Try again with ```fhgpcie_fprog p _____file_baseband_____.mcs```
 * On second attempt you should see the message ``` Flash and .mcs contents are the same!```  in the console.
 * After programming, type ```reboot```

### Initial tests to check if everything works fine after FPGA programming.
 * Print the HW/SW version of the platform by typing: ```print_version```  
 ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_18_print_version.jpg)
 * Valid HW and SW versions should be seen. as shown in the baove figure. If not, turn off SBC safely type ```shutdown -h now ``` and start it again.

 * Test if GNSS satellites can be acquired by typing: ```acquire_os -9.58e6 L1 lsb f ``` type ``` acquire_os --help``` for details
 ![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_19_acq_acquire_os.jpg)

 * Acquisition results for GPS L1 with roof antenna, using the above command:
![GOOSE_Embedded_booting_complete](https://github.com/Fraunhofer-IIS/ogre/blob/master/getting_started_embedded_platform_pics/getting_started_embedded_20_acquired_os_gps.jpg)