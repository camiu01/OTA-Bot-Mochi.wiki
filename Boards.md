# Boards

Use exactly one of these boards. Other revisions (new LCD 1.69, AMOLED V1 / SH8601) are **not** supported.

| Board | Display | PSRAM | Release asset prefix |
| --- | --- | --- | --- |
| Waveshare ESP32-S3-Touch-LCD-1.69 **OLD** | ST7789 240x280 | **disabled** | `mochi-lcd-169-` |
| Waveshare ESP32-S3-Touch-AMOLED-1.8 **V2** | CO5300 368x448 | **OPI** | `mochi-amoled-18-v2-` |

Both have the QMI8658 IMU. The LCD has a buzzer; the AMOLED adds an ES8311 audio codec, AXP2101 PMU and microSD.

> [!WARNING]
> Never enable OPI PSRAM on the LCD OLD: it claims the buzzer and power-control pins → continuous beeping and
> I2C crashes. Never flash one board's image onto the other.

Power from a regulated USB source; never connect a vehicle's 12 V line directly. Battery and charging circuits
are not validated yet.

Details: [BOARDS.md](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/BOARDS.md) · [Hardware validation](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/HARDWARE_VALIDATION.md)
