**Supported Operating Systems:**

* Ubuntu 14.04 LTS (trusty) 64Bit

**Setup the GOOSE PC platform**

1. Unmount the GOOSE LNA board with antenna and disconnect the MMCX cable

1. Replace the Single Board Computer (SBC) by the delivered riser card and connect the MMCX cable

1. Connect the prepared setup to a free PCIexpress slot of the PC

1. Connect an antenna to the SMA connector (backplane riser card)

1. Download the GOOSE Debian package for x86/64: https://github.com/Fraunhofer-IIS/ogre/releases

1. Install the package on the PC: ```sudo dpkg -i PACKAGE_NAME```

1. Install the package dependencies: ```sudo apt-get -y -f install```

1. Create an upstart script ```/etc/init/fhgpcie.conf``` with the following content:

 ```
start on runlevel [2345]

script
    SYMLINK=/dev/fhgpcie
    OWNER_GROUP=root:dialout
    MOD=770
    rm -f $SYMLINK
    for device_path in $(ls -1d /sys/bus/pci/devices/*) ; do
        VENDOR=$(cat $device_path/vendor)
        DEVICE=$(cat $device_path/device)
        if [ "$VENDOR" = "0x10ee" ] && [ "$DEVICE" = "0x7024" ] ; then
            RESOURCE=$device_path/resource0
            chown $OWNER_GROUP $RESOURCE
            chmod $MOD $RESOURCE
            ln -s $RESOURCE $SYMLINK
            chown -h $OWNER_GROUP $SYMLINK
            chmod $MOD $SYMLINK
            break
        fi  
    done
end script
 ```

1. Add the user to the group "dialout": ```sudo adduser USERNAME dialout```

1. Reboot

1. Enable/disable antenna power (4.5V DC, max. 80mA). It is disabled by default. Overcurrent is indicated by the LED on the front-end board (V603).

 ```
antenna_power_on
antenna_power_off
 ```

1. Check the gain of the front-end with `read_sample_rec`. If it shows no Gaussian distribution, press the reset button on the front-end board (S400). With the _-s_ option the signal can be selected.

 ```
(goose-arm-rootfs-build)root@goose:~# read_sample_rec -s E1
sh: 1: /usr/bin/lsof: not found
finished
-8|o
-7|o
-6|o
-5|o
-4|--o
-3|--------------o
-2|--------------------------------------------o
-1|-------------------------------------------------------------------------------o
 0|-----------------------------------------------------------------------------o
 1|------------------------------------------o
 2|-------------o
 3|-o
 4|o
 5|o
 6|o
 7|o
 ```
 ```
(goose-arm-rootfs-build)root@goose:~# read_sample_rec -s E5
sh: 1: /usr/bin/lsof: not found
finished
-8|o
-7|o
-6|o
-5|o
-4|--o
-3|---------------o
-2|---------------------------------------------o
-1|-------------------------------------------------------------------------------o
 0|------------------------------------------------------------------------------o
 1|-------------------------------------------o
 2|-------------o
 3|--o
 4|o
 5|o
 6|o
 7|o
 ```

1. The receiver program is called `ogre_console`. The receiver program streams the measurement data to STDOUT.

1. The output format of the receiver is OGRP. See https://github.com/Fraunhofer-IIS/ogrp.

1. If you want access remotely to the GOOSE PC the package `openssh-server` has to be installed.