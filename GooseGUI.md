If you are running ogre_console with a GOOSE (whether embedded or not) you can use GooseGUI to display the measurements.
Make sure you start ogre_console with the tcp interface (--ogrp-output 1).
1) Start ogre_console with the option you want (e.g. --gps-l1 --galileo-e1 --galileo-e5) & --ogrp-output 1
2) Start GooseGUI
3) Set the right hostname and tcp port
4) Click connect (and check if it says "Connected" otherwise your hostname or port is not correct or there are no tcp messages)
5) Wait sometime, as it need a bit to display the measurements


You can use the check boxes to hide or show the GPS, Galileo or Glonass C\N_0 measurements.
Additionally you can adjust the Skyplot to hide or show the GPS, Galileo or Glonass satellties.
The upper box shows:
* the Status (FIX/NO_FIX)
* how much satellites are tracked
* and the PVT solution


***

Open issues:
* if you chose something else as the GPS time, the output "Time (GPS)" of the PVT solution will not adjust.