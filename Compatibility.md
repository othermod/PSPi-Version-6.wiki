This guide will help you determine what needs to be purchased, and get you started with assembling and setting up the PSPi 6.

## PSP Shell

#### Supported PSP Cases

- PSP 1000 Shell: The PSPi is designed only for the original PSP 1000 series. This should be compatible with any model in the original 1000 series, such as PSP-1000, 1001, or 1002.

## Raspberry Pi Models
  - **40-pin Versions**: Compatible with all models featuring a 40-pin GPIO header. The PSP shell houses the Raspberry Pi Zero, Zero 2W, and CM4 with no case modification needed. It will NOT house the larger Raspberry Pi 3, 4, and 5 boards.
  - **Compute Module 4**: Can be used with the optional CM4 Carrier board.
  - **Installation Ease**:
    - 40-pin models: Direct plug-and-play with a pre-soldered header. USB data connection requires soldering two wires.
    - CM4 boards: Solder-free setup using the CM4 Carrier.

## RAM and Storage Recommendations

#### RAM Recommendations

- **For Emulation**: Any RAM amount is probably fine.
- **For Full Operating Systems**: At least 4GB of RAM on the CM4 is recommended, and the more the better.

#### Storage Recommendations

##### Raspberry Pi Compute Module 4 (CM4)

- **eMMC Storage**: Slightly faster at bootup, but the storage size is fixed. You cannot use an SD card in the eMMC version.
- **Lite Version**: Flexible, uses SD cards for storage. Best if you expect to store large amounts of data.
  - **Maximum Size**: Up to 1TB, but I have only tested up to 128GB.
  - **Recommended Speed**: UHS-I U3 or higher.

## OS Performance and Battery Life Considerations

#### Raspberry Pi Zero

- Runs 16-bit era games well; struggles with PlayStation 1 and N64.
- Good when using a lightweight OS and performing basic tasks.
- Will give the longest time between battery charges, between 4 and 18 hours depending on the task.

#### Raspberry Pi Zero 2W

- Runs 16-bit era games smoothly; many PlayStation 1 games play well.
- Better multitasking and improved performance in OS.
- Still very efficient, and will give a long use time between 3 and 12 hours depending on screen brightness.
- This is my personal favorite, because it balances performance and play time.

#### Raspberry Pi Compute Module 4 (CM4)

- Wider emulation compatibility, plays PlayStation 1 games well. Plays many PSP games well, but not all.
- Supports a variety of 32-bit and 64-bit operating systems.
- Battery life will not be as good when using the CM4, and you can expect 2-4 hours, maybe up to 6.
