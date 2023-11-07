## Features

#### Video and Display Features
- **LCD Compatibility:** This is designed for a high resolution [800x480 LCD](https://www.ebay.com/itm/4-3-inch-800x480-IPS-TFT-LCD-Module-All-Viewing-Optional-TouchScreen-Display-/292806918081?mkcid=1&mkrid=711-53200-19255-0&siteid=0&campid=5338322564&customid=&toolid=10001&mkevt=1), but works with many 40-pin LCDs.
- **Color Depth**: Supports 21-bit and 24-bit DPI for different Raspberry Pi models.
    - 21-bit DPI 777 when using 40-pin Raspberry Pi boards.
    - 24-bit DPI 888 when using the Raspberry Pi CM4.
- **Brightness Control:** 8 levels of adjustment available via display button.
- **On Screen Display:** Gives feedback when some conditions change.
  - **Brightness:** Provides real-time feedback when adjusting brightness levels.
  - **Battery Status and Charge Levels:** Displays real-time battery status and charge levels.
  - **Volume and Mute Controls:** Immediate feedback displayed when adjusting volume or muting audio.
  - **WiFi Status:** Displays information regarding WiFi connection.

#### Power Management Features
- **Power On/Off:** Graceful startup and shutdown with a momentary push switch. More details in the Input section.
- **Charging and Battery Management**: Efficient charging with real-time battery status.
    - Supports 3.7v batteries with a JST PH 2.0mm connector.
    - Charge using the miniUSB or barrel jack (at up to 1.35 amps).
    - The board works when no battery is installed, using only external power.
    - Efficient charging using a switching regulator with minimal heat generation.
    - Auto shutdown when the battery is depleted.
    - Auto forced power-off when the battery voltage drops below 3.08v.
- **Power Supply and USB**: Supports external USB power input and provides output power to external USB devices. The miniUSB port does not provides power to external devices unless the PSPi is powered on, with one exception. If the barrel jack is plugged in, the power from the barrel jack will pass through directly to the miniUSB port. This is useful when a USB device needs extra power.

#### Audio Features
- **Audio Quality:** PWM audio signal processed through a low-noise buffer and filters for enhanced quality.
- **Headphone Integration:** Automatic speaker muting upon headphone connection.
- **Volume and Mute Controls:** Adjustable via buttons, with immediate feedback displayed on the OSD.

#### Input/Output and Control Features
- **Switches and Buttons:** Various controls for power modes, display brightness, and volume.
  - **Power Switch:** Has multiple functions.
    - **Power On:** Sliding upward momentarily powers the PSPi on.
    - **Power Off:** When on, another momentary press will shut the OS down and power the PSPi off.
    - **Forced Power Off:** Holding it upward for 3-5 seconds will force the PSPi to power off.
    - **Sleep:** Placing it into the Hold position will activate a locked sleep mode, disabling audio, input, and the LCD. More details below.
  - **Left Switch:** Used to cycle between high power and power efficiency modes (programmable).
    - **Power Save Mode:** Engaged by putting the left switch in the down position. More details in the Efficiency section.
  - **Display Button:**
      - Pressing the Display button will cycle the backlight through 8 brightness levels.
      - Holding the Display button for 2 seconds will set the current brightness level as the default brightness at bootup.
  - **Mute Button:**
      - A press will mute the speakers and headphones, and disable the audio electronics
      - Another press will re-enable and unmute the audio
  - **Volume Buttons:**
      - Press or hold Vol - or + to adjust the volume.
- **LED Indicators:** Indicate SD/eMMC activity, WiFi status, and power status.
  - SD and eMMC activity indicator is above the left switch.
  - WiFi connection status indicator is below the left switch (programmable).
  - Power status is indicated by the right LED. Normal status is a green LED, which turns orange for charging or low battery.
- **RTC (Real-Time Clock):** Maintains time and date when powered off.
- **Microcontroller:** Atmega8a manages essential functions to reduce Raspberry Pi load.
- **Solder Pads:** Additional inputs for expanded functionality.
  - **Additional Inputs:** The board includes pads for 2 additional analog axes (a single joystick) and two additional buttons.
  - **I2C:** The board includes pads for SDA and SCL, enabling the use of additional I2C devices.
  - **Touch:** Includes the connections necessary to use a touch panel. More details will come at a later time if I can get this working.

#### Efficiency Features
- **Power Save Mode:** Reduces power consumption and indicates status via the battery outline color.
  - The left switch puts the Raspberry Pi into a lower power mode using the governor.
  - This will also disable WiFi, depending on whether it's configured to do that.
  - Power save mode is disabled when the PSPi is plugged in and charging.
- **Sleep Mode:** Reduces power consumption while in "standby". The Raspberry Pi doesn't have a sleep mode, but this is the next best thing.
  - The ATmega microcontroller will turn off the screen and cut power to the audio circuits, giving a reduction in power consumption.
  - The controls are locked to prevent any accidental inputs during sleep.
  - The Raspberry Pi detects that the device is entering sleep mode, pauses the drivers, and switches the CPU governor to powersave mode. If RetroArch is running, it will also be paused to save resources.
  - This will also disable WiFi, if it's configured to do that.
- **Mute:** Reduces power usage by disabling audio circuits.
- **Component Selection:** The design is optimized for minimal power consumption, using as many of the Raspberry Pi's integrated features as possible.
- **Code Efficiency:** All functionalities are programmed in C for optimal performance.
