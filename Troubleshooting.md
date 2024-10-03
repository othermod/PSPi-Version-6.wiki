## 🔧 Common Issues and Solutions

### 🔌 CM4 Not Powering Off After Shutdown

**Issue:** The PSPi doesn't power off after shutdown when using a CM4.

**Cause:** Recent CM4 firmware update changed shutdown behavior.

**Solution:** 
1. Visit the [EEPROM page](https://github.com/othermod/PSPi-Version-6/tree/main/rpi/eeprom)
2. Follow the instructions to change the shutdown setting.

---

### 🖥️ No Image on PSPi

**Possible Causes and Solutions:**

1. **CM4 Carrier Switch Position:**
   - Verify the switch is in the correct position:
     - SD/eMMC position: When booting from SD card or internal eMMC
     - USB Boot position: Only when flashing firmware or OS to CM4

2. **OS Flashing Issues:**
   - Verify the OS was correctly flashed to the SD card
   - Use Raspberry Pi Imager for flashing
   - Check that the SD card is in good working condition

---

### 🚫 PSPi Not Fully Booting

**Issue:** System doesn't complete the boot process.

**Common Cause:** Custom username and password settings in Raspberry Pi Imager.

**Solution:** 
- Avoid setting custom username and password for RetroPie or Lakka images
- These custom settings can break the image

**Note:** If you've already set custom credentials, reflash the image without custom settings.

---

## 📞 Need More Help?

If you're still experiencing issues after trying these solutions, consider:
1. Double-checking all hardware connections
2. Trying a different SD card or OS image
3. Seeking help in the othermod Discord channel