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
 * Shut down PC from the terminal using **```sudo shutdown -h now```** and switch off power at rear power switch
 * Open PC-housing on the left side
 * Unplug antenna cable
 * Unplug the GOOSE power connector
 * Remove PCIe slot bracket screw along with the main slot screw
![link goose_pc_with_description](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/goose_pc_with_description.jpg)

 * Remove the complete GOOSE receiver from the PC motherboard.
 * Remove GOOSE PCIe plugin card
 * Remove the two plastic screws from the PCIe adapter card (connection PC - GOOSE-receiver) and keep them near by
 * Unplug PCIe Riser card from SMARC connector
 * After removing the PCIe Riser card the setup looks like:
![goose_pc_1](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/goose_pc_1.jpg)

 * Unplug the Frontend as and plug in Single Board Computer (SBC) into SMARC connectorshown below:
![goose_pc_add_sbc](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/goose_pc_add_sbc.jpg)

 * Plug-in the Frontend again. 
 * Fix the SBC on GOOSE with the two plastic screws. As shown below:
![goose_sbc_with_description](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/goose_sbc_with_description.jpg)

## Empty PRoPART housing
 * Start with an empty PRoPART housing:
![empty_PRoPART_housing](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/empty_PRoPART_housing.jpg)

## PRoPART housing with connectors and GOOSE PC version receiver
 * Add the corresponding connectors and cables
![PRoPART_housing_with_interfaces_and_GOOSE_PC_version_receiver](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/PRoPART_housing_with_interfaces_and_GOOSE_PC_version_receiver.jpg)

## Connect USB2.0 cable to service Frontend GUI vendor requests
 * Connect the USB2.0 serial cable, **please use the lower port of SBC as pointed in the picture**
![usb_2_cable_imx6_FE_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/usb_2_cable_imx6_FE_a.jpg)
![usb_2_cable_imx6_FE_b](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/usb_2_cable_imx6_FE_b.jpg)

## Connect USB2.0 serial control interface cable
 * USB on the go, for kernel booting and accessing the SBC directly.
![usb_serial_ctrl_iface_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/usb_serial_ctrl_iface_a.jpg)
![usb_serial_ctrl_iface_b](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/usb_serial_ctrl_iface_b.jpg)

## Connect CAN Bus connector
![CAN_BUS_connection](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/CAN_BUS_connection.jpg)

## Connect Fan connector
![Fan_connection_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/Fan_connection_a.jpg)
![Fan_connection_b](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/Fan_connection_b.jpg)

## SD card cable connection
![SD_card_connector](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/SD_card_connector.jpg)

## Power supply connector
![power_supply_connector](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/power_supply_connector.jpg)

## PPS output and Antenna input connection
![PPS_connector](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/PPS_connector.jpg)
![PPS_out_antenna_in_connection](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/PPS_out_antenna_in_connection.jpg)

## USB 3.0 connection
![USB_3_0_connection_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/USB_3_0_connection_a.jpg)

## Ethernet connection (Type: RJ45)
![ethernet_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/ethernet_a.jpg)
![ethernet_b](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/ethernet_b.jpg)

## USB 2.0 connection
![usb_2_0_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/usb_2_0_a.jpg)
![usb_2_0](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/usb_2_0.jpg)

## Plug in SD card
![insert_sd_card](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/insert_sd_card.jpg)

## Final product
![complete_connection_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/complete_connection_a.jpg) ![final_product_a](https://github.com/Fraunhofer-IIS/ogre/blob/master/howto_setup_SBC_from_PC_pics/final_product_a.jpg)


