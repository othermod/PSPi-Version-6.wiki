## OS Images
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

***

**Custom Operating System Setup Instructions**

If you're looking to set up your own operating system for the PSPi Version 6 project, you'll need to do a few things to get up and running.

Full instructions are available in the [GitHub repository](https://github.com/othermod/PSPi-Version-6/tree/main/rpi):

***

## Flashing OS Images

### For CM4 Lite Boards (without eMMC)
To flash an OS image onto a CM4 Lite board, follow these steps:

1. **Prepare Your MicroSD Card**: Insert a MicroSD card into your computer.

2. **Download and Install Raspberry Pi Imager**: If not already installed, download and install the Raspberry Pi Imager from the [official Raspberry Pi website](https://www.raspberrypi.com/software/).

3. **Select the OS Image in Raspberry Pi Imager**: Launch the Raspberry Pi Imager, choose the downloaded OS image for the PSPi Version 6 project.

4. **Choose Your SD Card**: Select the MicroSD card you have inserted.

5. **Write the Image**: Click 'Write' to flash the OS image to the MicroSD card.

6. **Eject the SD Card**: Safely eject the SD card from your computer once the process is complete.

### For eMMC and Lite Boards
For CM4 boards with eMMC, the Raspberry Pi Imager will recognize the CM4 as a standard SD card after setting up with rpiboot. Here's how to do it:

1. **Set the CM4 Carrier Switch**: Switch to the USB boot position on the CM4 Carrier, and power the PSPi on.

2. **Connect the CM4 to Your Computer**: Use a USB cable to connect the CM4 board to your computer.

3. **Run rpiboot**: After installing rpiboot from the [Raspberry Pi GitHub repository](https://github.com/raspberrypi/usbboot), execute it. This makes the eMMC on the CM4 appear as a mass storage device to your computer.

4. **Use Raspberry Pi Imager**: Open Raspberry Pi Imager, and the CM4's eMMC should now be recognized as if it were an SD card.

5. **Select and Flash the OS Image**: Choose and write your OS image to the CM4's eMMC using the standard process in Raspberry Pi Imager.

6. **Switch Back to SD/eMMC Boot**: Power the PSPi off by holding the power switch, then reset the switch on the CM4 "Carrier" to SD/eMMC boot for operating system startup after flashing.

### Note
There are two primary methods for flashing the OS:

- **Direct SD Card Method**: This involves inserting the MicroSD card directly into your computer and using Raspberry Pi Imager or similar software.
- **USB Connection Method (rpiboot)**: This method is used for flashing eMMC boards or CM4 Lite boards via a USB connection to the CM4. For CM4 Lite boards, this method is less efficient due to the slower USB 2.0 speed.
