### CM4 Not Powering Off After Shutdown
If the PSPi does not power off after shutdown when using a CM4, that's because the CM4 recently got a firmware update that changes how it functions at shutdown. To change this setting, follow the instructions on the [EEPROM page](https://github.com/othermod/PSPi-Version-6/tree/main/rpi/eeprom)

***

### No Image on PSPi
If using the CM4 Carrier, verify that the switch is in the correct position. It should be in the SD/eMMC position when booting from the SD card or internal eMMC. It should only be in the USB Boot position when flashing firmware or an OS to the CM4.

Verify that the OS was correctly flashed to the SD card. I have tested each image using Raspberry Pi Imager. Also verify that the SD card is in good working condition.

### PSPi Not Fully Booting
Make sure you didn't set a custom username and password (in Raspberry Pi Imager) for RetroPie or Lakka, because that can break the image.