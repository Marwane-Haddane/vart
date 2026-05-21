# VART (Voice-Activated Real-time Telemetry) Edge-AI Assistant

VART is a futuristic Edge-AI hardware console that bridges physical sensors, keypad authentication, and a visual browser HUD using an ESP32 hardware target (LilyGo T-A7670E R2) and a FastAPI backend powered by high-speed Groq LLMs.

---

## ⚡ Core Use Cases & Architectures

VART is designed as a modular core that can adapt to multiple high-impact scenarios:

### 1. Wireless Smart Home Automation (via ESP-NOW)
VART can operate as the central command node for your home without running any physical wires. It leverages the high-speed, low-latency **ESP-NOW** wireless protocol.
* **Master Node**: The VART console ESP32 (running this firmware). It receives voice commands from the Web HUD or physical keypad, validates credentials, and acts as the brain.
* **Slave (Esclave) Nodes**: Scattered throughout the house, controlling lights, relays, smart plugs, and appliances.
* When the user gives a voice instruction, the Master node decodes the command and broadcasts it instantly over ESP-NOW to trigger action on the receiving smart home devices.

![Smart Home Overview](images/brochure%20project.jpg)
*Fig 1: Smart Home architecture and control brochure.*

![ESP-NOW Hardware Config](images/esp%20used%20in%20the%20projcet.jpg)
*Fig 2: LilyGo ESP32 board used as the VART hardware gateway.*

---

### 2. Office & Bureau Productivity Assistant (via MCP)
VART can act as a proactive bureau companion for office workers. By integrating with **Model Context Protocol (MCP)**, the assistant can securely access your professional tools:
* **Task & Calendar Sync**: Look at VART or query it by voice to list your tasks, schedule meetings, or receive calendar alerts.
* **Email Management**: Keep track of new Gmail messages, draft responses, and summarize inbox traffic instantly.
* **Eye-Tracking & Voice Triggering**: With native hardware sensor integration, VART can wake up and respond fast just by looking in its direction or speaking.

---

### 3. Private Local Enterprise RAG Engine (100% Offline)
For corporate and enterprise security, VART can be fully decoupled from the cloud.
* **Local LLM**: Replace the cloud API with a local inference engine (such as Llama 3 via Ollama or Llama.cpp) running directly on local hardware.
* **Private RAG (Retrieval-Augmented Generation)**: Feed VART with your company's private documentation, manuals, and data sheets. The AI runs locally, ensuring that no sensitive corporate data ever leaves the local network.

---

## 🖥️ Web HUD Console Interface Walkthrough

The browser-based dashboard provides a real-time window into VART's system telemetry and cognitive state.

### A. Robot Connection & Hardware Status
This panel displays real-time connection status (WebSocket and Serial), serial port location, and authentication credentials. When unlocked via the physical keypad, it shifts visual states to reflect active clearance.

![Connection Status Panel](images/the%20stat%20of%20the%20robot%20connected%20or%20not.JPG)
*Fig 3: Connection Status Panel showing real-time port telemetry.*

### B. Cognitive Interaction & Voice Core
This module handles communication. Users can toggle the high-fidelity microphone (which records audio locally and sends it to Groq's Whisper API) or type direct queries. Subtitles show both raw transcription and VART's spoken response.

![Engagement Core](images/the%20part%20of%20the%20engagement%20by%20voice%20or%20txt%20with%20the%20robot.JPG)
*Fig 4: The voice and text engagement panel.*

### C. Live Log Stream Monitor
A scrolling terminal that streams serial communications directly from the ESP32 (such as sensor logs and keypad inputs) alongside internal FastAPI and AI processing logs.

![Live Log Monitor](images/the%20log%20monitor%20in%20the%20platform.JPG)
*Fig 5: The live system log monitor streaming telemetry.*

---

## 🤖 Future 3D Physical Form Factor

To take VART out of the browser and into the real world, the next phase is wrapping the hardware in a custom-designed **3D physical robot body**. Equipped with movable eyes, articulating limbs, and integrated speakers/microphones, VART will transition from a console HUD into an interactive, desk-friendly hardware companion.

![Future 3D Result](images/future%20result.jpeg)
*Fig 6: Concept render of the physical 3D-printed VART assistant.*

---

## 🚀 Quick Start Guide

### 1. Requirements
* Python 3.10+
* ESP32 LilyGo T-A7670E (or compatible ESP32 board)
* Libraries: `pyserial`, `fastapi`, `uvicorn`, `websockets`, `groq`

### 2. Running the Gateway
Set your Groq API key:
```bash
# Windows (PowerShell)
$env:GROQ_API_KEY="your-groq-api-key"

# Linux/macOS
export GROQ_API_KEY="your-groq-api-key"
```

Start the FastAPI application:
```bash
python main.py
```
The browser HUD will automatically launch at `http://127.0.0.1:8000`.
