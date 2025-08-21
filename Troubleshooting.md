# Troubleshooting 🔧

Common issues & fixes:

### ❌ ESP32 keeps rebooting after update
- Cause: Old firmware not erased correctly.
- Fix: Flash clean firmware via USB once, then try OTA again.

### ❌ Bluetooth device not visible
- Ensure ESP32 Bluetooth is enabled in firmware.
- Check power supply (low voltage = unstable BT).
- Restart ESP32 and retry.

---

💡 Tip: Always keep a **USB serial backup** handy in case OTA fails.
