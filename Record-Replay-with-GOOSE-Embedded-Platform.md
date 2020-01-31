Step wise procedure to set up GOOSE embedded platform V3 for Record-Replay with Notebook (having USB3.0):

Follow [[ Getting started with the GOOSE Embedded Platform Version3 ]] till the end

### Connect USB3.0 cable with notebook.
* Here we use Dell Notebook having USB3.0 (Type C) interface, as shown:

### Connect Ethernet cable from GOOSE with notebook.

### Make static IP address for GOOSE and notebook.
 * In order to communicate between the two.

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