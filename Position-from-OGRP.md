## How to calculate a position taking observations from Goose and navigation data from Septentrio

### Overview:
![GOOSE_with_rtk](https://github.com/Fraunhofer-IIS/ogre/blob/master/position_from_ogrp_with_rtklib/position_with_rtklib.jpg)

* check out RTKLIB according to chapter 'Build RTKLIB with OGRP support on SBC', 
  * make sure the executables 'convbin' and 'rnx2rtkp' are available then
* Run ogre_console and have RTCM3 data containing navigation data (ephemeris) for the same time span or start a reference receiver at the same time, e.g. Septentrio. 
  * In case of Septentrio: watch http://polarx5-3024878.guests.iis.fhg.de/ , check that it is running, 
  * Run Septentrio program 'RxControl', configure output in SBF
  * At the same time start ogre_console on the goose and save the output 
<br />`taskset -c 1 ogre_console --gps-l1 --cold-start > goose_test.ogrp`
<br />use the command options/parameters as necessary
* When the application(s) is stopped, convert the output to Rinex3.03
  * ogrp: `convbin -r ogrp -v 3.03 goose_test.ogrp` 
<br />watch that files goose_test.obs, goose_test.nav exist
  * septentrio: Tools->...convert to rinex... Bild
<br />files with names like 'SEPT2841.19I' and 'SEPT2841.19O' will be produced
* Now from the goose_test.obs and SEPT2841.19I a position can be calculated:
  * `rnx2rtkp --help`
  * `rnx2rtkp SEPT2841.19I goose_test.obs -p 0 -sys C -t `


