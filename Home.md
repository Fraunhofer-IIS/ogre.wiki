Welcome to the ogre wiki!

## Overview of platforms
There are three different varaints of the GOOSE platform. A PC-based version, a stand-alone version and a smart-antenna version. The PC-based version is a PCIexpress card, which can be connected to the PCIexpress slot of any x86_64 PC. The receiver software (tracking, message decoding, PVT)  runs on the PC. Ubuntu 16.04 LTS is the supported operationg system.

The other two variants are based on Kontron SMARC-sAMX6i. The baseband board is connected via PCIexpress as well. The used operating system for the "embedded" versions is the same as for the PC variant (Ubuntu 16.04 LTS). Because of that, software written based on the OgreAPI can be compiled and used on all platforms without changes.