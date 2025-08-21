<html><head></head><body><h1>ESP32 BLE OTA Library for Arduino &amp; PlatformIO</h1>
<p>This library enables <strong>ESP32 Bluetooth OTA firmware updates</strong> using <strong>BLE (Bluetooth Low Energy)</strong>. Developers can wirelessly update ESP32 firmware from mobile apps or BLE devices, ideal for <strong>Arduino</strong> and <strong>PlatformIO</strong> projects without USB or Wi-Fi.</p>
<p><a href="https://github.com/Raghav117/bluetooth_ota_firmware_update">View the full source code on GitHub</a></p>
<h2>Table of Contents</h2>
<ul>
<li><a href="#why-bluetooth-ota-for-esp32">Why Bluetooth OTA?</a></li>
<li><a href="#installation">Installation</a></li>
<li><a href="#how-to-use">How to Use</a><ul>
<li><a href="#basic-setup">Basic Setup</a></li>
<li><a href="#callbacks">Callbacks</a></li>
<li><a href="#example-workflow">Example Workflow</a></li>
</ul>
</li>
<li><a href="#writing-a-cross-platform-ota-client">Writing a Cross-Platform OTA Client</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
<li><a href="#faq">FAQ</a></li>
<li><a href="#use-cases">Use Cases</a></li>
<li><a href="#changelog">Changelog</a></li>
<li><a href="#further-reading">Further Reading</a></li>
<li><a href="#contributing">Contributing</a></li>
</ul>
<h2>Why Bluetooth OTA for ESP32? 🚀</h2>
<p>Updating firmware on ESP32 devices can be challenging, especially for boards deployed in the field without USB or Wi-Fi access. This <strong>Arduino-compatible BLE OTA library</strong> simplifies wireless firmware updates via Bluetooth, making it ideal for <strong>ESP32 OTA tutorials</strong> and IoT projects.</p>
<p><strong>Key Features</strong>:</p>
<ul>
<li>✅ <strong>No Wi-Fi Required</strong>: Works in offline environments, perfect for remote devices.</li>
<li>✅ <strong>Simple Integration</strong>: Add OTA with a few lines of code in Arduino IDE or PlatformIO.</li>
<li>✅ <strong>Configurable UUIDs</strong>: Customize Bluetooth service and characteristic UUIDs.</li>
<li>✅ <strong>Cross-Platform</strong>: Supports Android, iOS, and desktop BLE clients.</li>
<li>✅ <strong>Secure &amp; Reliable</strong>: Ensures data integrity with progress monitoring and error recovery.</li>
</ul>
<p>Whether you're building IoT devices, robotics, or consumer electronics, this library enables seamless <strong>Bluetooth firmware updates for Arduino</strong> and PlatformIO.</p>
<h2>Installation 📦</h2>
<p>Install the library via the <strong>Arduino Library Manager</strong>:</p>
<ol>
<li>Open Arduino IDE.</li>
<li>Go to <strong>Tools &gt; Manage Libraries</strong>.</li>
<li>Search for <strong>BLE OTA Update</strong>.</li>
<li>Select the latest version and click <strong>Install</strong>.</li>
</ol>
<p>For PlatformIO, add to your <code>platformio.ini</code>:</p>
<pre><code class="language-ini">lib_deps = Raghav117/bluetooth_ota_firmware_update
</code></pre>
<p><img src="https://github.com/user-attachments/assets/ad58ed92-fb4b-4d56-8a0d-f111dbd88461" alt="Arduino Library Manager showing BLE OTA Update library installation" title="Arduino Library Manager screenshot"></p>
<h2>How to Use 🖥️</h2>
<p>This section provides a <strong>Bluetooth firmware update Arduino</strong> example to get started with the library.</p>
<h3>Basic Setup</h3>
<p>Include the library and define custom UUIDs for the BLE service and characteristics:</p>
<pre><code class="language-cpp">#include &lt;BLEOtaUpdate.h&gt;

const char* CUSTOM_SERVICE_UUID = "12345678-1234-1234-1234-123456789ABC";
const char* CUSTOM_OTA_CHAR_UUID = "87654321-4321-4321-4321-CBA987654321";
const char* CUSTOM_COMMAND_CHAR_UUID = "11111111-2222-3333-4444-555555555555";
const char* CUSTOM_STATUS_CHAR_UUID = "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE";

BLEOtaUpdate bleOta(CUSTOM_SERVICE_UUID, CUSTOM_OTA_CHAR_UUID, CUSTOM_COMMAND_CHAR_UUID, CUSTOM_STATUS_CHAR_UUID);
const int LED_PIN = 2;
</code></pre>
<ul>
<li><strong>What UUIDs Do</strong>:<ul>
<li><strong>CUSTOM_SERVICE_UUID</strong>: Groups all OTA-related characteristics (like a container).</li>
<li><strong>CUSTOM_OTA_CHAR_UUID</strong>: Handles firmware binary transfer in chunks.</li>
<li><strong>CUSTOM_COMMAND_CHAR_UUID</strong>: Sends non-OTA commands (e.g., "LED_ON").</li>
<li><strong>CUSTOM_STATUS_CHAR_UUID</strong>: Reports OTA progress and status (e.g., "COMPLETED").</li>
</ul>
</li>
</ul>
<h3>Callbacks</h3>
<p>Set up callbacks to monitor OTA progress, status, commands, and connections:</p>
<pre><code class="language-cpp">void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);

  // Set callbacks
  bleOta.setOtaProgressCallback(onOtaProgress);
  bleOta.setOtaStatusCallback(onOtaStatus);
  bleOta.setCommandCallback(onCommand);
  bleOta.setConnectionCallback(onConnection);

  // Start OTA service
  bleOta.begin("ESP32-OTA-Device");
  Serial.println("Ready for OTA update via Bluetooth!");
}

void onOtaProgress(int progress) {
  Serial.printf("OTA Progress: %d%%\n", progress);
  // Example: Blink LED based on progress
  digitalWrite(LED_PIN, progress % 2);
}

void onOtaStatus(OtaStatus status) {
  if (status == OTA_COMPLETED) {
    Serial.println("OTA Update Finished!");
    digitalWrite(LED_PIN, HIGH);
  } else if (status == OTA_FAILED) {
    Serial.println("OTA Update Failed!");
    digitalWrite(LED_PIN, LOW);
  }
}

void onCommand(String cmd) {
  Serial.print("Received Command: ");
  Serial.println(cmd);
  if (cmd == "LED_ON") {
    digitalWrite(LED_PIN, HIGH);
  } else if (cmd == "LED_OFF") {
    digitalWrite(LED_PIN, LOW);
  }
}

void onConnection(bool connected) {
  Serial.println(connected ? "Device connected!" : "Device disconnected!");
}
</code></pre>
<ul>
<li><strong>Callbacks Explained</strong>:<ul>
<li><code>onOtaProgress</code>: Tracks firmware upload progress (0–100%).</li>
<li><code>onOtaStatus</code>: Reports OTA status (e.g., STARTED, COMPLETED, FAILED).</li>
<li><code>onCommand</code>: Handles custom commands (e.g., control an LED or motor).</li>
<li><code>onConnection</code>: Logs BLE connection/disconnection events.</li>
</ul>
</li>
</ul>
<h3>Example Workflow</h3>
<p>Here’s a minimal example to blink an LED during OTA:</p>
<pre><code class="language-cpp">#include &lt;BLEOtaUpdate.h&gt;

const char* CUSTOM_SERVICE_UUID = "12345678-1234-1234-1234-123456789ABC";
const char* CUSTOM_OTA_CHAR_UUID = "87654321-4321-4321-4321-CBA987654321";
const char* CUSTOM_COMMAND_CHAR_UUID = "11111111-2222-3333-4444-555555555555";
const char* CUSTOM_STATUS_CHAR_UUID = "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE";

BLEOtaUpdate bleOta(CUSTOM_SERVICE_UUID, CUSTOM_OTA_CHAR_UUID, CUSTOM_COMMAND_CHAR_UUID, CUSTOM_STATUS_CHAR_UUID);
const int LED_PIN = 2;

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  bleOta.setOtaStatusCallback([](OtaStatus status) {
    Serial.println(status == OTA_COMPLETED ? "OTA Success!" : "OTA Failed!");
    digitalWrite(LED_PIN, status == OTA_COMPLETED ? HIGH : LOW);
  });
  bleOta.begin("ESP32-OTA-Device");
}

void loop() {
  // No code needed in loop; OTA is handled by the library
}
</code></pre>
<p>More examples (minimal, advanced, UUID customization) are in the <a href="https://github.com/Raghav117/bluetooth_ota_firmware_update/tree/main/examples">Examples Folder</a>.</p>
<h2>Writing a Cross-Platform OTA Client 📱</h2>
<p>This section explains how to create a BLE client (e.g., a mobile app) to update ESP32 firmware. <strong>MTU</strong> (Maximum Transmission Unit) is the maximum data size per BLE packet, and <strong>chunk size</strong> splits the firmware for transfer.</p>
<h3>Step 0: Define UUIDs</h3>
<p>Ensure the client uses the same UUIDs as the ESP32 firmware:</p>
<pre><code class="language-javascript">const SERVICE_UUID = "12345678-1234-5678-9ABC-DEF012345678"; // OTA Service
const OTA_CHAR_UUID = "87654321-4321-8765-CBA9-FEDCBA987654"; // Firmware transfer
const COMMAND_CHAR_UUID = "11111111-2222-3333-4444-555555555555"; // Non-OTA commands
const STATUS_CHAR_UUID = "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE"; // Progress/notifications
</code></pre>
<h3>Step 1: Enable Bluetooth &amp; Permissions</h3>
<pre><code class="language-javascript">enableBluetooth();
requestPermissions();
</code></pre>
<h3>Step 2: Scan for OTA-Enabled Device</h3>
<pre><code class="language-javascript">startScan({ services: [SERVICE_UUID] });
const device = await userSelectsDeviceFromResults(); // Only OTA devices appear
</code></pre>
<h3>Step 3: Connect to the Device</h3>
<pre><code class="language-javascript">await device.connect({ timeout: 15000 });
await device.requestMtu(247); // Max packet size
</code></pre>
<h3>Step 4: Discover Services &amp; Characteristics</h3>
<pre><code class="language-javascript">const service = await device.getPrimaryService(SERVICE_UUID);
const otaChar = await service.getCharacteristic(OTA_CHAR_UUID);
const cmdChar = await service.getCharacteristic(COMMAND_CHAR_UUID);
const stsChar = await service.getCharacteristic(STATUS_CHAR_UUID);
</code></pre>
<h3>Step 5: Select Firmware File</h3>
<pre><code class="language-javascript">const firmware = await pickFile({ extensions: [".bin"] });
if (!firmware) throw new Error("No firmware selected");
</code></pre>
<h3>Step 6: Compute Chunk Size</h3>
<pre><code class="language-javascript">const chunkSize = (device.currentMtu &gt; 0 ? device.currentMtu : 23) - 3;
</code></pre>
<h3>Step 7: Start OTA Transfer</h3>
<pre><code class="language-javascript">await otaChar.writeWithoutResponse(new TextEncoder().encode("OPEN"));
await otaChar.writeWithoutResponse(
  new DataView(new ArrayBuffer(4)).setUint32(0, firmware.length, false).buffer
);
</code></pre>
<h3>Step 8: Send Firmware in Chunks</h3>
<pre><code class="language-javascript">for (const chunk of splitArray(firmware.bytes, chunkSize)) {
  await otaChar.writeWithoutResponse(chunk);
  await new Promise(resolve =&gt; setTimeout(resolve, 25)); // Avoid overflow
}
await otaChar.writeWithResponse(new TextEncoder().encode("DONE"));
</code></pre>
<h3>Bonus: Sending Non-OTA Commands</h3>
<p>Send custom commands via the Command Characteristic:</p>
<pre><code class="language-javascript">await cmdChar.writeWithoutResponse(new TextEncoder().encode("LED_ON"));
await cmdChar.writeWithoutResponse(new TextEncoder().encode("SPEED_80"));
</code></pre>
<p><strong>Summary</strong>:</p>
<ul>
<li>Scan, connect, and discover services.</li>
<li>Select and split firmware into chunks for OTA.</li>
<li>Confirm completion and disconnect.</li>
<li>Use the Command Characteristic for device control (e.g., toggle LEDs, adjust motor speed).</li>
</ul>
<p>See a full OTA client example in the <a href="https://github.com/Raghav117/bluetooth_ota_firmware_update/tree/main/examples">GitHub repository</a>.</p>
<h2>Troubleshooting 🛠️</h2>

Issue | Possible Cause | Solution
-- | -- | --
OTA stuck at 0% | MTU not negotiated | Request MTU=247 in the client app.
OTA fails midway | Chunk delay too short | Add a 20–30ms delay between packets.
Device not visible | Advertising not started | Call bleOta.begin("DeviceName") in setup().
Firmware upload fails | Wrong UUIDs | Ensure client UUIDs match firmware UUIDs.


<p>Refer to the <a href="https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/bluetooth/index.html">Espressif BLE Documentation</a> for advanced troubleshooting.</p>
<h2>FAQ ❓</h2>
<p><strong>Q1: How do I update ESP32 firmware over Bluetooth?</strong><br>A: Use this library to connect your ESP32 to a BLE client, select a <code>.bin</code> firmware file, and transfer it in chunks to the OTA partition. The ESP32 reboots with the new firmware.</p>
<p><strong>Q2: Is it compatible with Arduino IDE?</strong><br>A: Yes! Install via Arduino Library Manager and follow the example code.</p>
<p><strong>Q3: Does it work with PlatformIO?</strong><br>A: Absolutely. Include the library in <code>platformio.ini</code> and use the same OTA workflow.</p>
<p><strong>Q4: Can I send commands during OTA?</strong><br>A: Yes, the Command Characteristic allows sending instructions like “LED_ON” or “RESET.”</p>
<p><strong>Q5: Is Wi-Fi required?</strong><br>A: No, BLE OTA works over Bluetooth, ideal for offline ESP32 devices.</p>
<p><strong>Q6: What devices can act as BLE clients?</strong><br>A: Android, iOS, and desktop BLE clients. Ensure the client supports firmware chunk transfer.</p>
<h2>Use Cases / Real-World Applications 💡</h2>
<ul>
<li><strong>IoT Devices</strong>: Update smart home devices or sensors without USB or Wi-Fi.</li>
<li><strong>Robotics Projects</strong>: Push firmware to robots for iterative development.</li>
<li><strong>Consumer Electronics</strong>: Update prototypes wirelessly during field testing.</li>
<li><strong>Field-Deployed Devices</strong>: Manage remote sensors or monitoring equipment.</li>
<li><strong>Educational Projects</strong>: Teach OTA and BLE concepts with ESP32 boards.</li>
<li><strong>Command-Control Devices</strong>: Send instructions (e.g., toggle LEDs, adjust parameters) alongside OTA.</li>
</ul>
<h2>Changelog 📜</h2>
<ul>
<li><strong>v1.0.0 (2025-08-01)</strong>: Initial release with BLE OTA support, custom UUIDs, and example client.</li>
<li><strong>v1.1.0 (2025-08-15)</strong>: Added progress monitoring and error recovery enhancements.</li>
</ul>
<p>Check the <a href="https://github.com/Raghav117/bluetooth_ota_firmware_update/releases">Releases</a> for the latest updates.</p>
<h2>Further Reading 📖</h2>
<ul>
<li><a href="https://dev.to/raghav_garg_4b50a27930fe3/introducing-esp32-bluetooth-ota-firmware-update-library-64f">Dev.to: Introducing ESP32 Bluetooth OTA Library</a></li>
<li><a href="https://medium.com/@RaghavG1999/introducing-esp32-bluetooth-ota-firmware-update-library-89cec9b31d45">Medium: ESP32 BLE OTA Tutorial</a></li>
<li><a href="https://bleotaupdate.hashnode.dev/introducing-esp32-bluetooth-ota-firmware-update-library">Hashnode: Bluetooth OTA for ESP32</a></li>
<li><a href="https://www.arduino.cc/en/Reference/ArduinoBLE">Arduino BLE Guide</a></li>
<li><a href="https://docs.platformio.org/en/latest/">PlatformIO Documentation</a></li>
</ul>
<h2>Contributing 🤝</h2>
<p>Feedback, suggestions, and pull requests are welcome! To contribute:</p>
<ol>
<li>Open an issue on <a href="https://github.com/Raghav117/bluetooth_ota_firmware_update/issues">GitHub</a>.</li>
<li>Join the discussion on <a href="https://x.com/search?q=ESP32%20BLE%20OTA">X</a> or Arduino/PlatformIO forums.</li>
<li>Submit a pull request with your improvements.</li>
</ol>
<p>Thank you for helping improve this <strong>ESP32 OTA library</strong>!</p></body></html>ESP32 BLE OTA Library for Arduino & PlatformIO