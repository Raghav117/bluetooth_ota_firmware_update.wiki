Welcome to the bluetooth_ota_firmware_update wiki!

# How it Works 🚀

This library enables **Bluetooth OTA firmware updates** for ESP32 boards.

1. Upload the OTA-enabled firmware to your ESP32.
2. On your phone/laptop, connect via Bluetooth.
3. Select the new firmware file (`.bin`).
4. The ESP32 receives the binary in chunks.
5. Device reboots → new firmware active ✅

This avoids needing USB every time you flash.
