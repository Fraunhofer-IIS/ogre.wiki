## embedded platform
The SBC supplier provided us with an SD card image with a "Linaro" build. This is a ubuntu derivative so there should be no problems regarding the distribution choice. To be able to build and try out programs for the target platform OS without needing the hardware we provide a development package which should make this process as easy as possible. The goal is to be able to start now to show if there are problems building for the target platform, e.g. when using special x86 instructions or x86-only libraries, etc. Inside this 
package you find a README with instructions, a "hello world" example and a "chroot"-shell script using schroot to provide an emulated ARM-environment in a chroot (http://en.wikipedia.org/wiki/Chroot). Inside this chroot environment you should be able to build and execute any program that should also run on the target platform as long as no hardware access is tried.


### How to build a "Hello World" program for embedded platform

* install qemu-arm-static and schroot: <br>
 `sudo apt-get install qemu-arm-static schroot`
* download the latest version of arm_package and kontron_image <br>
 https://github.com/Fraunhofer-IIS/ogre/releases
* the md5sum should be checked: <br>
 `md5sum -c checksum.md5`
* unpack the arm-package: <br>
`tar -xvf goose-arm-package-$(VERSION)-Linux.tar.gz`
* change to ARM rootfs: <br>
`img_path=/PATH/TO/KONTRON-IMAGE goose-arm-package-$(VERSION)-Linux/bin/goose-chroot.sh`
* build and execute the hello world program for ARM (included in arm_package): <br>
`cd /PATH/TO/EXAMPLE`<br>
`make`<br>
`./hello_world`