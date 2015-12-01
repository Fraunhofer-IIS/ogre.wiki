**To start with this GOOSE board follow the commands below:**

1. Provide power to the Main Power Plug in GOOSE Board.(It is a floppy drive power cable similar to a standard pc power supply in the colour white).   
2. Check if the 4 LED (V400, V401, v402, V407) lights are blinking on the FPGA Board.They are enabled after the power is on.
2. Connect the pysical cable connections: HDMI cable, keyboard and LAN cable.
3. Check the LAN connection is enabled with ifconfig 
5. The screen should be enabled when connecting the HDMI cable and keyboard must work.
6. Now to access the gooseSW, call the following commands:
  `ssh goose` with paswd `root`
7. Run the following receiver sw commands to check if the acquisition and tracking works


 `read_samples_rec`  #To read the samples from the frontend

 `tst_fft_acq`       #Test the acquisition works

 `taskset -c 1 ogre_console` 
