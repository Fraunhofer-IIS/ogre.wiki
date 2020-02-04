Step wise procedure to set up GOOSE embedded platform V3 for Record-Replay with Notebook (having USB3.0):

### Follow [[ Getting started with the GOOSE Embedded Platform Version3 ]] till the end

### Interface connections
 * Connect USB3.0 and ethernet cables with GOOSE, as shown below: 
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_01_usb3_0_eth_connection.jpg)

 * Here we use Dell Notebook having USB3.0 (Type C) interface, as shown:
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_02_after_connection.jpg)

### Make static IP address for notebook.
 * In order to communicate between GOOSE and notebook both needs to have a static IP.
 * Type ```ifconfig ``` to check the IP address and ethernet port as:
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_03_not_static_not_connected_notebook.jpg)
 * ethernet port in above example is ``` enx00e04c3605c9 ``` and no IP is assigned

 * Set IP to static for notebook, open file ``` sudo vim /etc/network/interfaces ``` and edit the file as shown:
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_04_static_ip_notebook.jpg)

 * Type ``` sudo ifdown enx00e04c3605c9 ```
 * Type ``` sudo ifup enx00e04c3605c9 ```

 * Type ```ifconfig ``` to check if static IP is assigned for the port ``` enx00e04c3605c9 ```
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_05_static_ip_notebook_assigned.jpg)

### Run the python script
  * In GOOSE SBC root folder or any other place type ```
flexiband_uart.py``` to run the python script for handling the usb request from FX3.
  * If there is an error (like: can not import PCIeAccess or Properties) while executing the "flexiband_uart.py" then:
   * Make sure the following two files exist
    * "PCIeAccess.py" and "Properties.py" in ```
root@goose-sbc-1:~/goose# ```

### Record
 * Make sure to connect the GNSS Antenna cable with GOOSE **Antenna_in**.

 * Disable the replay. Open GOOSE SBC terminal, as from step 6 above
  * Type ```
disable_replay ```
 
 * Start the flexiband GUI. Open another console in MGSE and go to ```
....../flexiband/build ```
  * Type ```
./FLEXIBAND_GUI ``` (To open the GUI)

 * For single band L1 recording, select ```
GOOSE_L1 ``` variant in GUI, enter the path, file name and time for recording and then, press record to start recording.

### Replay
 * Enable the replay. Open GOOSE SBC terminal:
  * Type ```
enable_replay ```
 
 * Start the flexiband GUI. Open another console in GOOSE and go to ```
..................../flexiband/build ```
  * Type ```
./FLEXIBAND_GUI ```

 * Then in GUI, select variant: ```
Replay I-1m (L1_E1abc_B1_G1)/1 ```, specify the already recorded file and then, press ```
run ``` or ```
playback ```

 * FrontendGUI => Frequency differs from GNSS Metadata file and selected variant! Click ```
OK ```

### Run the receiver program
 * Type ```
 nice -n -20 taskset -c 1 ogre_console --gps-l1 --galileo-e1 --cold-start --log-ch-states ```

 * If you want to send the ogrp outupt to GOOSE GUI then add also ```
--ogrp-output=1 ```

### Turn off SBC safely
 * Type ```
shutdown -h now ```
  * To turn off the SBC from terminal and then turn off the power supply. (Don't turn off the power supply, while GOOSE is running)