This library enables ESP32 Bluetooth OTA (Over-the-Air) firmware updates using BLE (Bluetooth Low Energy). It allows developers to update ESP32 firmware wirelessly from mobile apps or other BLE devices, without needing USB connections.

👉 [View the full source code on GitHub](https://github.com/Raghav117/bluetooth_ota_firmware_update)

# How it Works 🚀

Updating firmware on ESP32 devices can often be tricky — especially when your boards are deployed in the field or don’t have easy USB access. Traditionally, most developers rely on Wi-Fi-based OTA updates, but what if your project doesn’t always have Wi-Fi?

That’s where my new library comes in:
**👉 BLE OTA UPDATE — (Over-The-Air) Firmware Update**

This Arduino-compatible library allows you to upload new firmware wirelessly via Bluetooth, making updates simple, reliable, and flexible.

**🔧 Why Bluetooth OTA for ESP32?**

    ✅ No Wi-Fi required — works even in offline environments.
    ✅ Simple integration — just a few lines of code in Arduino IDE.
    ✅ Configurable UUIDs — you can customize the Bluetooth service/characteristic.
    ✅ Cross-platform — works with Android, iOS, and desktop BLE clients.
    ✅ Secure & Reliable — ensures data transfer integrity during firmware upload.



If you’re working on IoT projects, robotics, or consumer electronics, Bluetooth OTA makes firmware updates accessible even without network access.
📦 Library → ESP32 Bluetooth OTA Update
📚 Examples → All Examples Here
📦 Installation

**You can install the library directly from the Arduino Library Manager:**    

- Open Arduino IDE
- Go to Tools > Manage Libraries
- Search for: BLE OTA Update
- Select Latest Version
- Click Install
<img width="830" height="260" alt="Screenshot 2025-08-21 at 3 22 40 PM" src="https://github.com/user-attachments/assets/ad58ed92-fb4b-4d56-8a0d-f111dbd88461" />

Arduino Library Manager

🖥️ How to Use
Here’s a minimal example to get started:

```
#include <BLEOtaUpdate.h>
const char* CUSTOM_SERVICE_UUID = "12345678-1234-1234-1234-123456789ABC"; 
const char* CUSTOM_OTA_CHAR_UUID = "87654321-4321-4321-4321-CBA987654321"; 
const char* CUSTOM_COMMAND_CHAR_UUID = "11111111-2222-3333-4444-555555555555"; 
const char* CUSTOM_STATUS_CHAR_UUID = "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE"; // Create BLE OTA instance with custom UUIDs BLEOtaUpdate bleOta(CUSTOM_SERVICE_UUID, CUSTOM_OTA_CHAR_UUID, CUSTOM_COMMAND_CHAR_UUID, CUSTOM_STATUS_CHAR_UUID);
const int LED_PIN = 2;
```

Create an object bleOta to manage OTA over Bluetooth.
Define an LED pin to give feedback.

📌 What each UUID does:
**1. CUSTOM_SERVICE_UUID**
👉 This is the main service UUID that groups all OTA-related characteristics. Think of it as a container for OTA operations.

**2. CUSTOM_OTA_CHAR_UUID**
👉 This characteristic is dedicated to firmware transfer. The new firmware binary is sent in chunks to this UUID.

**3. CUSTOM_COMMAND_CHAR_UUID**
👉 This characteristic handles general commands (other than firmware update). For example, you can send control instructions or configuration commands through it.

**4. CUSTOM_STATUS_CHAR_UUID**
👉 This characteristic is used for sending responses back from the ESP32. Whether it’s an OTA status update or an acknowledgment for a command, this is where the ESP32 replies.

```
void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);

  // Set up callbacks
  bleOta.setOtaProgressCallback(onOtaProgress);
  bleOta.setOtaStatusCallback(onOtaStatus);
  bleOta.setCommandCallback(onCommand);
  bleOta.setConnectionCallback(onConnection);

  // Start OTA service
  bleOta.begin("ESP32-OTA-Device");

  Serial.println("Ready for OTA update via Bluetooth!");
}
```

    Serial.begin(115200); → starts serial communication.
    pinMode(LED_PIN, OUTPUT); → LED is set for output (you can blink it during OTA)

```
void onOtaProgress(int progress) {
  Serial.printf("OTA Progress: %d%%\n", progress);
}

bleOta.setOtaProgressCallback(onOtaProgress);
```

👉 This is called whenever firmware is being uploaded.

    The library will repeatedly call your onOtaProgress function with percentage (0–100).
    Example: update progress bar in app, blink LED according to progress, etc.

```
void onOtaStatus(OtaStatus status) {
  if (status == OTA_COMPLETED) {
    Serial.println("OTA Update Finished!");
    digitalWrite(LED_PIN, HIGH);  // Turn LED ON
  }
  else if (status == OTA_FAILED) {
    Serial.println("OTA Update Failed!");
    digitalWrite(LED_PIN, LOW);   // Turn LED OFF
  }
}

bleOta.setOtaStatusCallback(onOtaStatus);
```

👉 This is called when OTA status changes. Example statuses: STARTED, COMPLETED, FAILED.


```
void onCommand(String cmd) {
  Serial.print("Received Command: ");
  Serial.println(cmd);

  if (cmd == "LED_ON") {
    digitalWrite(LED_PIN, HIGH);
  } else if (cmd == "LED_OFF") {
    digitalWrite(LED_PIN, LOW);
  }
}

bleOta.setCommandCallback(onCommand);`
```

👉 This is called when the ESP32 receives a custom command via Bluetooth.

    Your library probably exposes a Command Characteristic UUID separate from the OTA firmware UUID.
    This allows the mobile app (or PC) to send custom data/commands like "LED_ON", "RESET", "GET_INFO" etc.

```
void onConnection(bool connected) {
  if (connected) {
    Serial.println("Device connected!");
  } else {
    Serial.println("Device disconnected!");
  }
}

bleOta.setConnectionCallback(onConnection);
```

👉 Called when a device connects or disconnects.
Useful for logging or enabling/disabling some functionality.

👉 More examples (minimal, advanced, UUID customization) → Examples Folder

**📱 Writing a Cross-Platform OTA Client**
**🔑 Step 0: Define UUIDs**

Every BLE service and characteristic is identified by a UUID. Make sure these match on ESP32 firmware and your mobile app.

```
SERVICE_UUID        = "12345678-1234-5678-9ABC-DEF012345678"   // OTA Service
OTA_CHAR_UUID       = "87654321-4321-8765-CBA9-FEDCBA987654"   // Firmware transfer
COMMAND_CHAR_UUID   = "11111111-2222-3333-4444-555555555555"   // Non-OTA commands
STATUS_CHAR_UUID    = "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE"   // Progress/notifications// Scan for device exposing our OTA Service UUID
```

**📶 Step 1: Enable Bluetooth & Permissions**

```
enableBluetooth()
requestPermissions()
```

**🔍 Step 2: Scan for OTA-enabled Device**

```
startScan(filterByService: SERVICE_UUID)
device = userSelectsDeviceFromResults() //👉 Only devices advertising your OTA Service UUID will show up.
```

**🔗 Step 3: Select the device and connect**

```
connect(device, timeout=15s)
requestMtu(device, 247)   // max packets → 512
```

**📡 Step 4: Discover Services & Characteristics**

```
service = getPrimaryService(device, SERVICE_UUID)
otaChar = getCharacteristic(service, OTA_CHAR_UUID)
cmdChar = getCharacteristic(service, COMMAND_CHAR_UUID)     
stsChar = getCharacteristic(service, STATUS_CHAR_UUID)
//👉 OTA = firmware transfer, Command = extra instructions, Status = progress updates.
```

**📂 Step 5: User Selects Firmware File**

```
firmware = pickFile(extensions=[".bin"])
if (!firmware) abort("No firmware selected")
//👉 Always let the user pick a valid .bin firmware file.
```

**📦 Step 6: Compute Chunk Size**

```
chunkSize = (currentMtu(device) > 0 ? currentMtu(device) : 23) - 3
//👉 BLE packets have limits; firmware is split into smaller chunks.
```

**🚀 Step 7: Start OTA Transfer**

```
await writeWithoutResponse(otaChar, utf8.encode("OPEN"))
await writeWithoutResponse(
  otaChar,
  (ByteData(4)..setUint32(0, _firmwareData!.length, Endian.little)).buffer.asUint8List(),
);
```
//👉 First, tell ESP32 to prepare for OTA and share the firmware file size.

**📤 Step 8: Send Firmware in Chunks and Done**

```
// Send firmware data in chunks
for (final chunk in split(firmware.bytes, chunkSize)) {
  await writeWithoutResponse(otaChar, chunk);
  await Future.delayed(const Duration(milliseconds: 25)); // 20–30 ms
}  // avoid overflow & allow flash writes

// Send DONE
await writeWithResponse(otaChar, utf8.encode("DONE"));
//👉 Tell ESP32 the transfer is complete.
```

**Bonus: Sending Non-OTA Commands**

You can interact send custom instructions via the Command Characteristic:

```
writeWithoutResponse(cmdChar, utf8.encode("LED_ON"))
writeWithoutResponse(cmdChar, utf8.encode("SPEED_80"))
//👉 This way, ESP32 is not only updatable but also remotely controllable.
```

**

```
✅ In summary:
```
**

    

- Scan → Connect → Discover services
-     Pick firmware → Split into chunks → Send OTA
-     Confirm completion → Disconnect

Besides firmware updates, you can also use the Command Characteristic to send simple instructions from your client to the ESP32. For example, you might send commands like turn on or turn off the motor, toggle LED, or get some cool stuff.

This allows you to extend the same OTA framework for general device control without writing a separate Bluetooth service.

🔗 For a working example of an OTA Client implementation, check out the [GitHub repository](https://github.com/Raghav117/bluetooth_ota_firmware_update/tree/main/examples)

**_🏁 Conclusion_**

Over-the-Air (OTA) firmware updates are a game-changer for IoT development. Instead of juggling USB cables or worrying about physical access to your ESP32, you can now update devices wirelessly over Bluetooth with just a few lines of code.

> This library simplifies the entire process by:

    Offering a ready-to-use OTA service and characteristic
    Allowing you to configure UUIDs for flexibility
    Supporting command-based communication in addition to OTA updates

Whether you’re building a smart gadget, a robotics project, or a consumer product, Bluetooth OTA ensures your devices stay up-to-date, secure, and future-proof.

👉 You can try it today using the example client from the GitHub repo

##     I’d love to hear your thoughts! Feedback, suggestions, and pull requests are always welcome — feel free to open an issue or contribute directly on [GitHub](https://github.com/Raghav117/bluetooth_ota_firmware_update)


## 🛠️ Troubleshooting

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| OTA stuck at 0% | MTU not negotiated properly | Make sure to request MTU = 247 in client app |
| OTA fails midway | Chunk delay too short | Add a small delay (20–30ms) between packets |
| Device not visible in scan | Advertising not started | Call `bleOta.begin("DeviceName")` in `setup()` |
| Firmware upload fails | Wrong UUIDs | Ensure client UUIDs match firmware UUIDs |


## 📖 Further Reading
- [Dev.to introduction](https://dev.to/raghav_garg_4b50a27930fe3/introducing-esp32-bluetooth-ota-firmware-update-library-64f)  
- [Medium article](https://medium.com/@RaghavG1999/introducing-esp32-bluetooth-ota-firmware-update-library-89cec9b31d45)  
- [Hashnode blog](https://bleotaupdate.hashnode.dev/introducing-esp32-bluetooth-ota-firmware-update-library)  


## ❓ FAQ
Q1: How do I update ESP32 firmware over Bluetooth?
A: Use the BLE OTA Update library. Connect your ESP32 to a BLE client (mobile or desktop), select the .bin firmware file, and the library will transfer it in chunks to the OTA partition. After completion, the ESP32 reboots with the new firmware.

Q2: Can I use this library with Arduino IDE?
A: Yes! The library is fully compatible with Arduino IDE. Install it via Arduino Library Manager, include it in your sketch, and follow the setup and callback examples to start OTA updates.

Q3: Does it work with PlatformIO?
A: Absolutely. You can include the library in your platformio.ini project, and the same BLE OTA workflow applies—scan, connect, and transfer firmware chunks to your ESP32.

Q4: Can I send commands to my ESP32 during OTA?
A: Yes. The library includes a Command Characteristic UUID that allows you to send custom instructions (like LED_ON, RESET, or motor speed changes) while the OTA service runs.

Q5: Is Wi-Fi required for firmware updates?
A: No. BLE OTA works entirely over Bluetooth, making it ideal for offline or field-deployed ESP32 devices without internet access.

Q6: What devices can act as BLE clients?
A: Android, iOS, and desktop BLE clients can initiate OTA updates. Ensure the client app supports sending firmware chunks to the ESP32’s OTA characteristic.

## 💡 Use Cases / Real-World Applications

**IoT Devices**

Update firmware on smart home devices, sensors, or wearables without needing USB access or Wi-Fi connectivity.

**Robotics Projects**

Easily push new firmware to robots in labs or classrooms over Bluetooth, allowing quick testing and iterative development.

**Consumer Electronics Prototypes**

For gadgets in development or field-testing, you can update firmware wirelessly without disassembling devices.

**Field-Deployable ESP32 Devices**

Devices installed in remote locations (industrial sensors, monitoring equipment) can receive OTA updates via BLE, even offline.

**Educational Projects & Demos**

Perfect for teaching students about OTA, BLE communication, and firmware management on ESP32 boards.

**Command-Control Enabled Devices**

Use the Command Characteristic to send instructions like turning on LEDs, toggling motors, or changing device parameters while OTA runs.