**To start with this GOOSE board follow the commands below:**

1. Provide power to the Main Power Plug in GOOSE Board.(It is a floppy drive power cable similar to a standard pc power supply in the colour white).   
2. Check if the 4 LED lights are on the FPGA Board gets enable after the power is on , V400, V401, v402, V407.
2. Connect the pysical cable connections, HDMI cable, keyboard and LAN cable.
3. Check the LAN connection is enables with ifconfig 
5. The screen should be enabled when connecting the physical connnections
6. Now to access the goose SW call the following commands via `ssh goose` with paswd `root`
8. Run the following receiver sw commands to check if the acquisition and tracking works
5. Receiver SW commands:

 `read_samples_rec`

 `tst_fft_acq`

 `taskset -c 1 ogre_console`
