# ota-app for MeshCore-RS

Choose how to connect, press "Check device" and compare the model and the build. In the "From GitHub" section the matching firmware is set apart. You can also choose a file from disk. Press "Update firmware" and wait for the result in the log.

## Offline library

Before a field trip, open "Offline" → "Download set…". Choose the release, model and role, or leave "All boards" and "Both roles". The set contains the `.mcfw`, `.mcfd` and `.uf2` files published for them. Single downloads from the "From GitHub" section are saved in the library too.

On site, connect the device and press "Check device". Open "Offline" and choose a saved firmware. For a `.mcfd` delta the application checks the source build and the checksum. For UF2, choose the nRF52 bootloader mode or its USB drive. The file list and the firmware choice work without internet. If a download broke off, starting it again fetches the missing files.

The ".mcfd deltas only" filter shows the saved deltas. The label `r188 → r194` means an update from build r188 to r194.

The connection method and the board details are in the "Connection" card. Choosing a file and starting the installation are in the "Firmware" card. The bottom panel shows the current status. The "Expand" button opens the whole log.

In the log, tick the "Save log to Downloads" checkbox. When an operation finishes, the application saves its progress and errors to a separate `ota-app-*.txt` file in the system downloads folder.

- **USB.** Choose the serial port. For a .uf2, put the nRF52 into its USB bootloader and point to the board's drive. "Flash over USB" installs a full image on a supported ESP that runs MeshCore-RS and has a compatible two-slot layout. "New node with reset" also deletes the previous key and user data after confirmation.
- **First installation of MeshCore-RS from a `.mcfw`.** Choose the file for the exact ESP model and press "New node with reset". The application shows the model and role from the file. After confirmation it enters the bootloader by itself, erases the whole flash memory and writes the bootloader, the partition table and the application. To update a working node and keep its settings, use "Update firmware".
- **First installation over USB on an ESP32-S3 or ESP32-C6.** Choose the full `*-merged.bin` for the exact board model and press "Flash over USB". The application enters the bootloader by itself and writes the image, including the bootloader and the partition table. Writing overwrites the data in the image's area. "New node with reset" for a `*-merged.bin` erases the whole flash memory after confirmation.
- **Heltec V3 with the stock MeshCore layout.** Open an ordinary `Heltec_v3_*.bin` from flasher.meshcore.io and press "Flash over USB". The firmware is written to the other slot and the data partitions are kept. To change the layout, use the `*-merged.bin` for your board.
- **Update over Bluetooth.** Find the device by opening the connection window on it. A .bin file applies only to a board that accepts full unsigned application images.
- **Wi-Fi / TCP.** Enter the board's address on the local network. The default port is 5000. Use a signed .mcfw or a .mcfd delta for the installed build.
- **nRF52 bootloader (UF2).** Put the board into BLE OTA. Find the bootloader and choose the .uf2 for the model and role. This mode is meant for a compatible Nordic Legacy DFU with S140 6.1.1. A DFU ZIP package can also be saved from a .uf2.

| System | Release file |
| --- | --- |
| Windows x86 / x64 | `ota-app-1.3.2-Windows-x86-x64.exe` |
| macOS on Apple Silicon and Intel | `ota-app-1.3.2-macOS-Apple-Silicon.zip` |
| Linux on an x86-64 PC | `ota-app-1.3.2-Linux-PC-x86_64.tar.gz` |
| Linux on Raspberry Pi and other ARM64 | `ota-app-1.3.2-Linux-Raspberry-Pi-ARM64.tar.gz` |
| Raspberry Pi OS 32-bit (ARMv7/ARMv8) | `ota-app-1.3.2-Linux-Raspberry-Pi-ARMv7-32bit.tar.gz` |

On macOS, unpack the application. On Linux, unpack the archive and run ./MeshCore in a graphical session. USB needs user rights to the serial port; Bluetooth needs a working adapter and the system Bluetooth service.

Building for macOS and Linux: Python 3.11 with Tk, then bash build.sh ARCH in this folder. Linux needs Tk, Xvfb, xauth and binutils. For Windows: 32-bit Python 3.11, then windows/build.ps1 from this folder. The graphical client uses the meshcore-rs OTA, esptool and pyserial. The icon is taken from nw.ommesh.ru.
