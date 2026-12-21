# Quick start

1. Pick your [[board|Boards]].
2. From [Releases](https://github.com/camiu01/OTA-Bot-Mochi/releases) download, **from the same version**:
   `FLASHING.txt`, `SHA256SUMS.txt`, your board's `BUILD-INFO.txt` and its `*-full.bin`.
3. Verify the checksum:
   ```powershell
   Get-FileHash .\mochi-lcd-169-full.bin -Algorithm SHA256
   ```
4. Install esptool and flash at `0x0` (replace `COM3`, run only the line for your board):
   ```powershell
   python -m pip install esptool==5.4.0
   python -m esptool --chip esp32s3 --port COM3 write-flash 0x0 mochi-lcd-169-full.bin
   python -m esptool --chip esp32s3 --port COM3 write-flash 0x0 mochi-amoled-18-v2-full.bin
   ```
   Full images overwrite saved settings and IMU calibration. Don't unplug while writing.
5. Pair a phone: Android via the Chronos app, iPhone via Bluetooth (ANCS/AMS). Optional: save Wi-Fi for NTP
   time and Internet weather.

Without a phone you still get the eyes, desk tools, games, Drive and OBD.

Full guide: [INSTALLING.md](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/INSTALLING.md) · [Chronos](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/CHRONOS.md) · [Network](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/NETWORK.md)
