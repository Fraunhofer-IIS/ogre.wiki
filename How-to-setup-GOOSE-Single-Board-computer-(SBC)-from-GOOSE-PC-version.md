# How-to-setup GOOSE Single Board computer (SBC) from GOOSE PC version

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
|Fan ||5V, 0.9W | 01 |housing |
|Antenna cable |SMA | 01 ||internel use |
|PPS cable |SMA | 01 |internel use |
|SMA connector |SMA | 02 |internel use |

## Unplug GOOSE from PC and add SBC to it
 * Shut down PC{{{ sudo shutdown -h now }}} and switch off power at rear power switch
 * Open PC-housing on the left side
 * Unplug antenna cable
 * Unplug the GOOSE power connector
 * Remove PCIe slot bracket screw along with the main slot screw