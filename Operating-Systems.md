To get started quickly, you can download the pre-configured OS images provided:

- Download here: [OS Images for PSPi 6](https://drive.proton.me/urls/04X9SX1KG8#zOBARZruUlqs)
- Only the RetroPie images are currently available while I'm developing the software. More will come soon.

The following table outlines the images I have available for the various operating systems and Raspberry Pi models:

| Operating System | Zero (32-bit) | Zero 2W (32-bit) | Zero 2W (64-bit) | CM4 (32-bit) | CM4 (64-bit) |
|------------------|:-------------:|:----------------:|:----------------:|:------------:|:------------:|
| RetroPie         |      ☑️       |                  |                  |        ☑️    |              |
| Lakka            |               |        ☑️          |                  |      ☑️        |              |
| Ubuntu           |               |                  |                  |              |              |
| Raspberry Pi OS  |         ☑️      |       ☑️           |                  |     ☑️         |              |
| Batocera         |               |                  |                  |              |              |
| Kali             |          ☑️     |                  |                  |       ☑️       |              |

_Note: OS compatibility may vary across different Raspberry Pi models._

***

**Custom Operating System Setup Instructions**

If you're looking to set up your own operating system for the PSPi Version 6 project, you'll need to modify the config.txt file to ensure compatibility with your Raspberry Pi model and chosen OS. Here's how you can do it:

Step 1: Choose the Right Config File
Based on your Raspberry Pi model, download the appropriate config.txt file from our [GitHub repository](https://github.com/othermod/PSPi-Version-6/tree/main/configs):

Raspberry Pi Zero: Use the pi0.txt file.
Raspberry Pi CM4: Use the cm4.txt file.
Step 2: Incorporate the Config File
Different operating systems might have unique configurations in their config.txt files. To avoid conflicts:

For RetroPie and Raspberry Pi OS: You can simply replace the existing config.txt file with the one you downloaded.
For Other Operating Systems: To ensure that no essential configurations are lost, it's recommended to add the contents of the downloaded config.txt to the end of the existing file in your operating system.
Step 3: Additional Adjustments
Some operating systems may require additional adjustments or specific settings. Make sure to check the documentation of your chosen OS for any special requirements.

***

**Driver Installation Instructions**

To fully utilize the capabilities of your PSPi Version 6, you'll need to install several drivers that enable various functionalities. Below are the steps to install these drivers, which can be found in our [GitHub repository](https://github.com/othermod/PSPi-Version-6/tree/main/drivers).

Step 1: Download the Drivers
Navigate to the [drivers section](https://github.com/othermod/PSPi-Version-6/tree/main/drivers) of our GitHub repository and download the following drivers:

Main Program: Manages all i2c communication for board functions.
OSD (On-Screen Display): Displays the mute status, brightness level, volume level, and mute condition. (Note: Currently, the OSD is only compatible with 32-bit Linux systems.)
Gamepad: Creates a Linux gamepad for gaming operating systems.
Mouse: Provides mouse functionality for standard operating systems.
Both 32-bit and 64-bit Linux versions are available for all drivers, except the OSD, which is only available for 32-bit systems at this time.

Step 2: Installation
To install the drivers, follow these steps:

Copy the contents of the drivers folder to a folder on the SD card
Run the installation script included with each driver. This script will automatically install the driver on your system.
 - `make` will just compile the programs (main, osd, gamepad, and mouse)
 - `sudo make install` will install them to /usr/local/bin
 - `sudo make install-services` will install them and then install and start the services (and automatically load them at bootup)
