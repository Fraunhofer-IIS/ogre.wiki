## How to calculate a position taking observations from Goose and navigation data from Reference Receiver

### Overview:
![GOOSE_with_rtk](https://github.com/Fraunhofer-IIS/ogre/blob/master/position_from_ogrp_with_rtklib/position_with_rtklib.jpg)

### RTKLIB
* check out RTKLIB according to chapter 'Build RTKLIB with OGRP support on SBC', 
  * make sure the executables 'convbin' and 'rnx2rtkp' are available then
 
### Produce ogrp data (here observations) and RTCM data (here navigation data)
* If you do not have RTCM3 data for the relevant time span, produce them by a reference receiver, e.g. Septentrio 
  * if Septentrio is needed for this (S):
  * Install Septentrio SW "RxControl" to your laptop
  * watch http://polarx5-3024878.guests.iis.fhg.de/, check that it is running, 
<br />![SEPT_overview](https://github.com/Fraunhofer-IIS/ogre/blob/master/position_from_ogrp_with_rtklib/Septentrio1.jpg)
<br /> and check that view is updated regularly:
<br /><br />![SEPT_satellites](https://github.com/Fraunhofer-IIS/ogre/blob/master/position_from_ogrp_with_rtklib/Septentrio2.jpg) 
  * Connect laptop to Septentrio polarx5 by USB
  * Open Septentrio program 'RxControl', 
    * configure output in SBF: Logging -> RxControl Loggigng... -> select folder SBF, watch that GPS (relevant GNSS) is check marked, select folder 'File Naming' and specify a name here, e.g. sept_test1. Extension is .sbf by default.
    * Click button 'Start Logging'
* At the same time run ogre_console on the goose and save the output 
<br />`taskset -c 1 ogre_console --gps-l1 --cold-start > goose_test.ogrp`
<br />use the command options/parameters as necessary, e.g. more signals, <br />see `ogre_console --help`

* Stop applications after test time has passed
  * Goose: stop application by '^c'
  * Septentrio: click 'Stop Logging', watch `sept_test1_0000.sbf` exists, close the Logging mask

### Convert output to Rinex V3.03:
* Convert Septentrio output already within RxTools:
  *  from RxControl use Tools -> SBF Converter ->
<br />![SEPT_SBF_Converter](https://github.com/Fraunhofer-IIS/ogre/blob/master/position_from_ogrp_with_rtklib/RxControl_SBFConverter.jpg)
<br />![SEPT_Rinex_Conversion](https://github.com/Fraunhofer-IIS/ogre/blob/master/position_from_ogrp_with_rtklib/RxControl_RinexConversionOptions.jpg), 
<br />select 'OK', select 'Convert'
<br />Two files like `SEPT0350.20N` and `SEPT0350.20O`, navigation and observation data, have been created.
* move the result files to some dir 'evaluation', from where you can easily access the rtklib apps
* Convert ogrp by rtklib tool convbin: `~/rtklib/build/convbin -r ogrp -v 3.03 goose_test.ogrp` 
<br />watch that files `goose_test.obs`, `goose_test.nav` exist

### Calculate position
* Now from the `goose_test.obs` and `SEPT0350.20N` a position can be calculated:
  * inform about possible options: `rnx2rtkp --help`
  * `~/rtklib/build/rnx2rtkp SEPT0350.20N goose_test.obs -p 0 -sys G -t`
  * if no success, check the timestamps in both files, they must overlap
  * add traces by option, see <br />`rnx2rtkp --help` <br />`-x level  debug trace level (0:off) [0]`


