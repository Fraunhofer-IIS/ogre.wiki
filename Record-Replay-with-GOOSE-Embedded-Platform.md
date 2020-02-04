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
 * If the IP is still not assigned, reboot the notebook and check the ```ifconfig ```

### Make static IP address for GOOSE.
 * Set IP to static for GOOSE, open file ``` sudo vim /etc/network/interfaces ``` and edit the file as shown:
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_06_set_static_ip_GOOSE.jpg)
 * ethernet port in above example is ```eth1```

 * Type ``` sudo ifdown eth1```
 * Type ``` sudo ifup eth1```

 * Type ```ifconfig ``` to check if static IP is assigned for the port ```eth1```
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_07_static_ip_assigned_GOOSE.jpg)

 * If the IP is still not assigned, reboot the notebook and check the ```ifconfig ```

### Connect to GOOSE from notebook via IP
 *  Type ``` ssh root@192.168.178.4 ``` password is ``` root``` 
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_08_connect_to_goose_via_ip.jpg)

### Run the python script
  * In GOOSE SBC root folder or any other place type ```
flexiband_uart.py``` to run the python script for handling the usb request from FX3.

### Open the Frontend GUI in notebook as:
 * Start the Frontend GUI in notebbok, go to the folder where the Frontend GUI is saved e.g. ```...../frontend/build ``` and type ```./Frontend_GUI ``` (To open the GUI)
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_09_frontend_detected.jpg)
 * Make sure that the GOOSE Frontend is detected as shown above.

### Record
 * Make sure to connect the GNSS Antenna cable with GOOSE **Antenna_in**.
 * Disable the replay from GOOSE terminal by typing ```disable_replay ```

 * For single band L1 recording, in the frontend GUI select variant ``` GOOSE_L1 ``` as shown:
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_10_selc_rec_variant.jpg)
 * Select the correct configurations: enter the path, file name and time for recording, enable AGC, and then press record to start recording as shown with red arrows in the picture below
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_11_selc_rec_conf.jpg)

 * It is always better to analyse the histogram and spectrum before starting the recording to check if everything is working fine. 
 * L1 frequency spectrum
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_13_rec_L1_spectrum.jpg)
 * In the above picture we see the tone at ``` -9.58MHz``` which is the L1 Intermediate Frequency (IF) in the GOOSE frontend. It shows antenna is connected and the setup works as expected.
 * L1 histogram (Gaussian distribution as expected)
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_12_rec_L1_hist.jpg)

### Replay
 * Enable the replay. Open GOOSE SBC terminal and type ```enable_replay ```

 * For single band L1 replay, in the frontend GUI select variant ``` Replay I-1m (L1_E1abc_B1_G1)/1``` as shown:
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_14_selc_rep_var.jpg)

 * Then in the Frontend GUI, specify the already recorded file and then press ``` run ``` or ```playback ```
  ![GOOSE_Embedded_V3_components](https://github.com/Fraunhofer-IIS/ogre/blob/master/record_replay_with_GOOSE_V3_embedded_platform_pics/rec_rep_15_selc_rep_conf.jpg)

 * FrontendGUI => Frequency differs from GNSS Metadata file and selected variant! Click ``` OK ```

### Run the receiver program
 * Type ```nice -n -20 taskset -c 1 ogre_console --gps-l1 --galileo-e1 --cold-start --log-ch-states ```

 * If you want to send the ogrp outupt to GOOSE GUI then add also ```--ogrp-output=1 ```
 * After 27-30 secs the output of the receiver shoud contains 3D position fix based on the replayed file (if the recorded file contains atleast 4 satellites with elevation greater the 45 degrees and gaving Dilusion Of Precision (DOP) less than 2.5).

### Turn off SBC safely type ```shutdown -h now ```
  * To turn off the SBC from terminal and then turn off the power supply. (Don't turn off the power supply, while GOOSE is running)