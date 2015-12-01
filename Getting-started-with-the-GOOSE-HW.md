# To start with this Board follow the commands below:
1. Give power to the GOOSE Board via power cable with 12V to start  
2. Check the pysical cable connections for HDMI cable, keyboard and LAN cable 
3. Check the ethernet connection with ifconfig 
4. Check if the light is enable on the frontend 
5. The screen should enable when connecting the physical connnections
6. Can also connect to the board via calling `ssh goose` with paswd `root`
8. Run the following receiver sw commands to check if the acquisition and tracking works
5. Receiver SW commands:

 `read_samples_rec`

 `tst_fft_acq`

 `taskset -c 1 ogre_console`
