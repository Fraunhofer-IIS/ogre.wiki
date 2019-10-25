## List of cables and connectors required
| Name | Details | Quantity | Comments |
| ---- | ------- | -------  | -------- |
|USB3.0 cable |cable type A to A | 01 |for external connection |
|USB2.0 cable |cable type A to A | 02 |one internal and one external use (ext: serial control interface) |
|USB2.0 cable |FTDI cable TTL-232RG-VSW3V3-WE | 01 |internel use IMX-serial to CYPRESS controller |
|USB2.0 cable |FTDI cable TTL-232RG-VSW1V8-WE | 01 |internel use serial control interface |
|USB3.0 connector |housing connector | 01 |internel use |
|USB2.0 connector |housing connector | 02 |internel use |
|Ethernet connector |housing RJ45 | 01 |internel use |
|Power connector |housing connector | 01 |internel use |
|Power switch |housing ON-OFF switch | 01 |internel use |
|SD card connector |housing micro SD card connector | 01 |internel use |
|RS232 connector |housing female connector | 01 |internel use |
|Fan |5V, 0.9W | 01 |housing |
|Antenna cable |SMA | 01 ||internel use |
|PPS cable |SMA | 01 |internel use |
|SMA connector |SMA | 02 |internel use |

## Unplug GOOSE from PC and add SBC to it
 * Shut down PC {{ sudo shutdown -h now }} and switch off power at rear power switch
 * Open PC-housing on the left side
 * Unplug antenna cable
 * Unplug the GOOSE power connector
 * Remove PCIe slot bracket screw along with the main slot screw
![goose_pc_with_description](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_pc_with_description.jpg)

 * Remove the complete GOOSE receiver from the PC motherboard.
 * Remove GOOSE PCIe plugin card
 * Remove the two plastic screws from the PCIe adapter card (connection PC - GOOSE-receiver) and keep them near by
 * Unplug PCIe Riser card from SMARC connector
 * After removing the PCIe Riser card the setup looks like:
![goose_pc_1](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_pc_1.jpg)

 * Unplug the Frontend as shown below:
![goose_pc_2](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_pc_2.jpg)

 * Plug in Single Board Computer (SBC) into SMARC connector
![goose_pc_1](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_pc_add_sbc.jpg)

 * Plug-in the Frontend again. 
 * Fix the SBC on GOOSE with the two plastic screws. As shown below:
![goose_pc_1](https://github.com/Fraunhofer-IIS/ogre/blob/master/goose_sbc_with_description.jpg)

## Empty PRoPART housing
 * Start with an empty PRoPART housing:
{{attachment:empty_PRoPART_housing.JPG ||height="550"}}

= PRoPART housing with connectors and GOOSE PC version receiver =
 * Add the corresponding connectors and cables 
{{attachment:PRoPART_housing_with_interfaces_and_GOOSE_PC_version_receiver.JPG ||height="600"}}

= Connect USB2.0 cable to service Frontend GUI vendor requests =
 * Connect the USB2.0 serial cable, please use the lower port of SBC as shown in the picture [[https://wiki01.iis.fhg.de/los/How-to-setup%20GOOSE%20Single%20Board%20computer%20%28SBC%29%20from%20GOOSE%20PC%20version#USB_2.0_connection | step 10]]

{{attachment:usb_2_cable_imx6_FE_a.JPG ||height="500"}} {{attachment:usb_2_cable_imx6_FE_b.JPG ||height="500"}}

= Connect USB2.0 serial control interface cable =
 * USB on the go, for kernel booting and accessing the SBC directly.

{{attachment:usb_serial_ctrl_iface_a.JPG ||height="500"}} {{attachment:usb_serial_ctrl_iface_b.JPG ||height="500"}}

= Connect CAN Bus connector =
{{attachment:CAN_BUS_connection.JPG ||height="500"}}

= Connect Fan connector =
{{attachment:Fan_connection_a.JPG ||height="500"}} {{attachment:Fan_connection_b.JPG ||height="500"}}

= SD card cable connection =
{{attachment:SD_card_connector.JPG ||height="500"}}

= Power supply connector =
{{attachment:power_supply_connector.JPG ||height="500"}}

= PPS output and Antenna input connection =
{{attachment:PPS_connector.JPG ||height="500"}} {{attachment:PPS_out_antenna_in_connection.JPG ||height="500"}}

= USB 3.0 connection =
{{attachment:USB_3_0_connection.JPG ||height="500"}}

= Ethernet connection (Type: RJ45) =
{{attachment:ethernet_a.JPG ||height="500"}} {{attachment:ethernet_b.JPG ||height="500"}}

= USB 2.0 connection =
{{attachment:usb_2_0_a.JPG ||height="500"}} {{attachment:usb_2_0.JPG ||height="500"}}

= Plug in SD card =
{{attachment:insert_sd_card.JPG ||height="500"}}

= Final product =
{{attachment:complete_connection_a.JPG ||height="500"}} {{attachment:final_product_a.JPG ||height="500"}}


