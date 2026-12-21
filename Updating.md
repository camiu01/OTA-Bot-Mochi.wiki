# Updating

After a first USB install, update wirelessly with the matching `*-app.bin` (never `*-full.bin`) from a release.

1. Save changed settings; keep Mochi on stable USB power.
2. Open **Settings → SYSTEM → Firmware update** (IT: **Aggiorna firmware**).
3. On saved Wi-Fi: scan the browser QR from a phone on the same network. Otherwise scan the Wi-Fi QR to join
   `Mochi-…`, then open `http://192.168.4.1`.
4. Upload the app image. Mochi validates it, switches slot and restarts.

The session lasts five minutes total, upload included. AMOLED also supports microSD updates.

Details: [OTA.md](https://github.com/camiu01/OTA-Bot-Mochi/blob/main/docs/OTA.md)
