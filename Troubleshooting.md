# Troubleshooting

| Symptom | Check |
| --- | --- |
| LCD beeps continuously / crashes | Build had PSRAM=OPI on the LCD OLD. Rebuild with PSRAM disabled, or flash the `mochi-lcd-169-` release. |
| Black or garbled screen | Wrong image for the board, or unsupported revision. See [[Boards]]. |
| Serial port missing | Use a data cable, close serial monitors, use the board's BOOT/RESET download mode. |
| Settings lost after flashing | Expected with `*-full.bin`; use OTA `*-app.bin` for later updates. |
| No time without phone | Save Wi-Fi for NTP ([Network](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/NETWORK.md)). |
| OBD not connecting | Enable OBD scan in Settings and open a Drive page; only BLE ELM327 dongles. |

Still stuck? Open an [issue](https://github.com/camiu01/OTA-Bot-Mochi/issues) with board, release version and what you saw.
