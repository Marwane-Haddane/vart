# VART Edge-AI Assistant Testing Guide

This guide details the step-by-step process to compile, flash, run, and verify the entire **VART Edge-AI system** (ESP32 Firmware + Python Backend + Web HUD UI).

---

## 🛠️ Step 1: Flash the ESP32 Firmware

### 1. Arduino IDE Setup
If you are using the Arduino IDE:
* Ensure you have installed the **ESP32 Board Support package** (via Board Manager: search `esp32` by Espressif Systems).
* Select the target board: **ESP32 Wrover Module** (or **ESP32 Dev Module**).

### 2. Install Required Libraries
Open the **Library Manager** (`Ctrl+Shift+I` or `Cmd+Shift+I`) and install the following:
* **Keypad** (by Mark Stanley, Alexander Brevig)
* **DHT sensor library** (by Adafruit)
* **Adafruit Unified Sensor** (dependency for DHT)
* **ArduinoJson** (v6 or v7)
* **LiquidCrystal_I2C** (by Frank de Brabander)

### 3. Upload the Code
1. Open the updated [espcode.ino](file:///c:/1Project/code_interst/ai/assisstant%20by%20esp/espcode.ino) in Arduino IDE.
2. Connect your **LilyGo T-A7670E R2** board to your PC via a USB-C cable.
3. Select the correct **COM Port** in Arduino IDE.
4. Click the **Upload** button.
5. Once complete, open the **Serial Monitor** at **115200 baud**. You should see the boot message:
   ```text
   [BOOT COMPLETE] Pin budget aligned perfectly.
   ```
   The LCD will display `[ X _ X ] SYSTEM LOCKED`.

---

## 🐍 Step 2: Set up the Python Backend

### 1. Activate the Virtual Environment
Open PowerShell or Command Prompt in the project workspace folder (`c:\1Project\code_interst\ai\assisstant by esp`) and run:

**PowerShell:**
```powershell
.\venv\Scripts\activate
```

**CMD:**
```cmd
venv\Scripts\activate.bat
```

### 2. Install Python Dependencies
Install the required packages listed in the requirements file:
```bash
pip install -r requirements.txt
```

### 3. Set the Groq API Key
Set your Groq API key in your terminal environment:

**PowerShell:**
```powershell
$env:GROQ_API_KEY="your_actual_groq_api_key"
```

**CMD:**
```cmd
set GROQ_API_KEY=your_actual_groq_api_key
```

*(Note: If you do not set this environment variable, the backend will attempt to fallback to a pre-defined key, but providing your own ensures you won't hit rate limits).*

---

## 🚀 Step 3: Run the Project

Run the Python server to link your Web HUD and hardware:
```bash
python main.py
```

### What Happens Automatically:
1. The server starts hosting the FastAPI/WebSocket service on `http://127.0.0.1:8000`.
2. A web browser window will automatically launch and open the **VART COGNITIVE CORE HUD** UI.
3. The Python console automatically scans your serial ports, identifies the ESP32 COM port, and links to it.
4. In the Web UI log console, you will see:
   ```text
   >> Connection linked to serial gateway: COMx
   >> System locked. Awaiting physical keypad passcode entry...
   ```
   The gateway state status indicator at the bottom changes to **SYS SECURED**.

---

## 🧪 Step 4: Verification Test Scenarios

Follow this testing checklist to verify everything works properly:

### 1. Keypad Authentication Test
* **Access Denied**:
  1. On the physical keypad, type `7890` (or any wrong code) and press `#`.
  2. The RGB LED should glow **solid Red**.
  3. The LCD should display `[ T _ T ] SAD PROTOCOL`.
  4. After 1.5 seconds, the RGB should turn off, and the LCD returns to the locked status.
* **Access Granted**:
  1. Type the secret code `1234` on the keypad and press `#`.
  2. The RGB LED should turn **solid Green**.
  3. The LCD should transition to `[ O _ O ] VART IDLE`.
  4. The Web UI status changes to **OPERATIONAL // SYSTEMS READY** with a cyan glowing grid. The mic turns on.

### 2. Telemetry Ingest Test
* Once unlocked, check the Web HUD UI. The **Temperature**, **Humidity**, and **Light** readings should update dynamically every 2 seconds with real values received from the DHT11 and LDR sensors on the ESP32.

### 3. Bidirectional Speech/Command Integration Test
* **Using Text**:
  1. Type *"turn on red light"* or *"set rgb red"* in the Web UI text input and press **Send**.
  2. You should see Groq's response output in the subtitles panel.
  3. At the end of the response, the backend intercepts the command tag `[CMD:RGB_RED]` and transmits `RGB_RED` to the ESP32.
  4. Verify that the physical RGB LED glows **Red**.
* **Using Speech**:
  1. Click **🎤 MIC IS OFF** to toggle the browser microphone.
  2. Speak aloud: *"Make the eyes sad."*
  3. Groq will respond, the browser will synthesize the voice output back to you, and the physical LCD will display `[ T _ T ] SAD PROTOCOL`.
