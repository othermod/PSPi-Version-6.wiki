## OS Images
To get started quickly, you can download a pre-configured OS image.

### othermod's OS Images
- Download here: [OS Images for PSPi 6 (othermod)](https://drive.proton.me/urls/04X9SX1KG8#zOBARZruUlqs)

The following table outlines the images made by othermod for the various operating systems and Raspberry Pi models:

| Operating System | Zero (32-bit) | Zero 2W (32-bit) | Zero 2W (64-bit) | CM4 (32-bit) | CM4 (64-bit) |
| ---------------- | :-----------: | :--------------: | :--------------: | :----------: | :----------: |
| RetroPie         |       ☑️       |        ☑️         |                  |      ☑️       |              |
| Lakka            |       ☑️       |        ☑️         |                  |      ☑️       |      ☑️       |
| Ubuntu           |               |                  |                  |              |      ☑️       |
| Raspberry Pi OS  |       ☑️       |        ☑️         |        ☑️         |      ☑️       |      ☑️       |
| Batocera         |               |                  |                  |              |      ☑️       |
| Kali             |       ☑️       |                  |                  |      ☑️       |              |
| Recalbox         |               |                  |                  |              |      ☑️       |

### Community's OS Images

The following table outlines the images made by members of the community:

| Operating System    | Created By |                           Zero (32-bit)                           |                         Zero 2W (32-bit)                          |                         Zero 2W (64-bit)                          |                           CM4 (32-bit)                            |                           CM4 (64-bit)                            |
| ------------------- | :--------: | :---------------------------------------------------------------: | :---------------------------------------------------------------: | :---------------------------------------------------------------: | :---------------------------------------------------------------: | :---------------------------------------------------------------: |
| RetroPie 4.8        |   Cozza    |                                                                   |                                                                   |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |
| Raspberry Pi OS 4.3 |   Cozza    | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |
| Batocera 39         |   Cozza    |                                                                   |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |
| Kali 2023.4         |   Cozza    |                                                                   |                                                                   |                                                                   |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |
| Lakka 5.0           |   Cozza    |                                                                   |                                                                   |                                                                   |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |
| Recalbox 9.1        |   Cozza    |                                                                   |                                                                   |                                                                   |                                                                   | [Download](https://github.com/CoryManson/PSPi-Version-6/releases) |

***

**Custom Operating System Setup Instructions**

If you're looking to set up your own operating system for the PSPi Version 6 project, you'll need to do a few things to get up and running.

Full instructions are available in the [GitHub repository](https://github.com/othermod/PSPi-Version-6/tree/main/rpi):

***
## Flashing OS Images

### For CM4 Lite Boards (without eMMC)
1. Insert a MicroSD card into your computer.
2. Download and install Raspberry Pi Imager from the [official Raspberry Pi website](https://www.raspberrypi.com/software/).
3. Launch Raspberry Pi Imager and select the downloaded PSPi 6 OS image.
4. Choose the inserted MicroSD card.
5. Click 'Write' to flash the OS image.
6. Safely eject the SD card after completion.

### For eMMC and Lite Boards
1. Install rpiboot from the [PSPi 6 GitHub](https://raw.githubusercontent.com/othermod/PSPi-Version-6/main/rpi/eeprom/rpiboot_setup.exe). This makes the eMMC appear as a mass storage device. 
2. Open Rpiboot (search for rpiboot in the Windows start menu). Rpiboot will start in a command window and wait for the CM4 to be detected.
3. Power the PSPi off, then set the CM4 Carrier switch to USB boot.
4. Connect the CM4 board to your computer using a miniUSB cable, and power on the PSPi back on. Rpiboot will see the CM4.
5. Open Raspberry Pi Imager (use the install process from Step 2 of the CM4 Lite process above), which will recognize the CM4's eMMC as an SD card.
6. Choose and write the OS image.
7. Power off the PSPi, then reset the CM4 Carrier switch to SD/eMMC boot.

### Note
- Inserting the MicroSD card into your computer is the best way to flash the OS when using CM4 Lite boards. The rpiboot method does work on both eMMC and Lite boards, but it is very slow due to the USB 2.0 speed.
