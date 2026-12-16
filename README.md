# ESP32-Web-Server-LED-Control
# ESP32 Wireless 12-LED Web Server Controller

A standalone, browser-controlled 12-LED lighting system powered by the **ESP32 DevKit V1**. Operating in Wi-Fi Access Point (AP) mode, the ESP32 hosts a local web interface at `192.168.4.1`, allowing instant wireless control over 6 Red and 6 Blue LEDs with multiple lighting modes—no external Wi-Fi router or internet connection required.

Created for the **AMIR ECE** YouTube channel.

## Features
* **Standalone Wi-Fi Access Point:** Connects directly to your smartphone or PC without needing an external router.
* **Responsive Web Dashboard:** Clean, mobile-friendly control interface hosted directly on the ESP32 (`http://192.168.4.1`).
* **Multiple Lighting Modes:** Includes individual/group control and dynamic patterns such as **Chaser** and **Center-Out** effects.
* **Low-Latency Local Control:** Fast HTTP request handling for real-time LED switching.

## Hardware Components
* 1x **ESP32 DevKit V1** (30-pin)
* 1x **30-Pin ESP32 Expansion Board** (optional, for stable prototyping)
* 6x **Red LEDs** (5mm)
* 6x **Blue LEDs** (5mm)
* 12x **220Ω Resistors**
* Breadboard & Jumper Wires

## Quick Start
1. **Circuit Assembly:** Connect the 12 LEDs (6 Red, 6 Blue) to the configured ESP32 GPIO pins, placing a 220Ω current-limiting resistor in series with each LED.
2. **Upload Code:** Open the `.ino` file in the Arduino IDE, select **DOIT ESP32 DEVKIT V1** under Boards, and upload the sketch.
3. **Connect via Wi-Fi:** Open your phone or computer's Wi-Fi settings and connect to the ESP32 Access Point network.
4. **Launch Controller:** Open a web browser and go to `http://192.168.4.1` to control the LEDs and switch lighting modes.

## Author
**Amir Mondal** — [AMIR ECE](https://www.youtube.com/@AMIRECE)
## Code
#include <WiFi.h>
#include <WebServer.h>
#include <DNSServer.h>

const char* ssid = "AMIR_ECE_12LED";
const char* password = "12345678";

WebServer server(80);
DNSServer dnsServer;

// 12 Safe PWM Pins for ESP32 DevKit V1 (30-Pin Expansion Board Ready)
const int ledPins[12] = {13, 14, 27, 26, 25, 33, 32, 23, 22, 21, 19, 18};
bool manualState[12] = {true, true, true, true, true, true, true, true, true, true, true, true};

int mode = 0;         // 0:Manual, 1:Blink, 2:Chaser, 3:Police(6+6), 4:Breathing, 5:CenterOut, 6:OFF
int brightness = 255; // 0 to 255
int speedMs = 120;    // Default 120 ms (Medium)
bool needUpdate = true;

unsigned long prevMillis = 0;
int stepIndex = 0;
int chaseDir = 1;
int waveVal = 0;
int waveDir = 5;

const char htmlPage[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AMIR ECE - 12 Channel Smart LED Controller</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Roboto, sans-serif; }
    body {
      background-color: #040914;
      background-image: 
        radial-gradient(circle at 50% 0%, rgba(14, 165, 233, 0.16) 0%, transparent 60%),
        linear-gradient(rgba(14, 165, 233, 0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(14, 165, 233, 0.04) 1px, transparent 1px);
      background-size: 100% 100%, 28px 28px, 28px 28px;
      color: #f8fafc;
      min-height: 100vh;
      padding: 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .container { width: 100%; max-width: 1080px; }
    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 10px 6px 18px;
      border-bottom: 1px solid rgba(56, 189, 248, 0.25);
      margin-bottom: 16px;
      flex-wrap: wrap;
    }
    .chip-badge {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: rgba(8, 20, 40, 0.9);
      border: 1.5px solid #00f0ff;
      box-shadow: 0 0 14px rgba(0, 240, 255, 0.35);
      border-radius: 12px;
      padding: 8px 12px;
      min-width: 78px;
    }
    .chip-badge span { font-size: 11px; font-weight: 800; color: #38bdf8; letter-spacing: 1px; margin-top: 3px; }
    .title-box { text-align: center; flex: 1; min-width: 220px; }
    .title-box h1 {
      font-size: clamp(24px, 4vw, 34px);
      font-weight: 900;
      font-style: italic;
      letter-spacing: 2px;
      color: #38bdf8;
      text-shadow: 0 0 12px rgba(0, 240, 255, 0.45);
    }
    .title-box h2 { font-size: clamp(13px, 2vw, 17px); font-weight: 600; color: #e2e8f0; margin-top: 2px; }
    .title-box p { font-size: 11px; color: #7dd3fc; letter-spacing: 2px; margin-top: 4px; text-transform: uppercase; }
    .ap-badge {
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(6, 30, 26, 0.85);
      border: 1.5px solid #10b981;
      box-shadow: 0 0 14px rgba(16, 185, 129, 0.3);
      border-radius: 14px;
      padding: 8px 14px;
    }
    .ap-text small { display: block; font-size: 10px; color: #94a3b8; font-weight: 600; }
    .ap-text strong { font-size: 13px; color: #34d399; letter-spacing: 0.5px; }
    .panel {
      background: linear-gradient(180deg, rgba(13, 25, 48, 0.92), rgba(8, 16, 34, 0.95));
      border: 1px solid rgba(56, 189, 248, 0.35);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.55);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 16px;
    }
    .sliders-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 14px;
      margin-bottom: 16px;
    }
    .slider-card {
      background: linear-gradient(180deg, rgba(14, 28, 54, 0.95), rgba(9, 18, 38, 0.95));
      border-radius: 15px;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .cyan-border { border: 1px solid rgba(0, 240, 255, 0.45); }
    .purple-border { border: 1px solid rgba(168, 85, 247, 0.45); }
    .slider-top { display: flex; justify-content: space-between; align-items: center; }
    .slider-title { display: flex; align-items: center; gap: 9px; font-size: 15px; font-weight: 600; color: #f1f5f9; }
    .val-pill-blue {
      background: rgba(2, 132, 199, 0.25);
      border: 1px solid #38bdf8;
      color: #fff;
      font-weight: 700;
      font-size: 15px;
      padding: 5px 14px;
      border-radius: 10px;
    }
    .val-pill-purple {
      background: rgba(126, 34, 206, 0.25);
      border: 1px solid #c084fc;
      color: #f3e8ff;
      font-weight: 700;
      font-size: 13px;
      padding: 4px 12px;
      border-radius: 10px;
      text-align: center;
      line-height: 1.2;
    }
    .val-pill-purple span { display: block; font-size: 10px; color: #d8b4fe; font-weight: 500; }
    input[type=range] {
      -webkit-appearance: none;
      width: 100%;
      height: 8px;
      border-radius: 6px;
      background: #1e293b;
      outline: none;
    }
    input[type=range].cyan-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 20px; height: 20px; border-radius: 50%;
      background: #e0f2fe; border: 3px solid #00f0ff;
      box-shadow: 0 0 12px #00f0ff; cursor: pointer;
    }
    input[type=range].purple-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 20px; height: 20px; border-radius: 50%;
      background: #f3e8ff; border: 3px solid #c084fc;
      box-shadow: 0 0 12px #c084fc; cursor: pointer;
    }
    .sec-header {
      text-align: center;
      font-size: 14px;
      font-weight: 800;
      letter-spacing: 1.5px;
      color: #7dd3fc;
      margin-bottom: 14px;
      text-transform: uppercase;
    }
    .modes-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 10px;
    }
    @media (max-width: 820px) {
      .modes-grid { grid-template-columns: repeat(3, 1fr); }
      .mode-btn.off-card { grid-column: span 3; }
    }
    .mode-btn {
      background: rgba(18, 33, 62, 0.85);
      border: 1px solid rgba(71, 85, 105, 0.6);
      border-radius: 13px;
      padding: 14px 8px;
      color: #e2e8f0;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: all 0.2s ease;
    }
    .mode-btn span { font-size: 12px; font-weight: 700; }
    .mode-btn.active {
      background: linear-gradient(180deg, #0284c7, #0369a1);
      border: 1.5px solid #38bdf8;
      box-shadow: 0 0 18px rgba(14, 165, 233, 0.65);
      color: #ffffff;
    }
    .mode-btn.off-card {
      background: linear-gradient(180deg, rgba(127, 29, 29, 0.65), rgba(69, 10, 10, 0.85));
      border: 1.5px solid #ef4444;
      color: #fecaca;
    }
    .mode-btn.off-card.active {
      background: linear-gradient(180deg, #dc2626, #991b1b);
      box-shadow: 0 0 20px rgba(239, 68, 68, 0.75);
      color: #fff;
    }
    .bottom-grid {
      display: grid;
      grid-template-columns: 3fr 1.15fr;
      gap: 16px;
    }
    @media (max-width: 820px) {
      .bottom-grid { grid-template-columns: 1fr; }
    }
    .panel-title {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 14px;
      font-weight: 700;
      color: #e2e8f0;
      margin-bottom: 14px;
    }
    .leds-grid {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 10px;
    }
    @media (max-width: 600px) {
      .leds-grid { grid-template-columns: repeat(4, 1fr); }
    }
    .led-card {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(71, 85, 105, 0.5);
      border-radius: 12px;
      padding: 10px 6px;
      text-align: center;
      cursor: pointer;
      color: #64748b;
    }
    .led-card strong { display: block; font-size: 12px; margin-top: 4px; color: #94a3b8; }
    .led-card small { display: block; font-size: 10px; font-weight: 800; margin-top: 2px; }
    .led-card.on {
      background: linear-gradient(180deg, rgba(6, 78, 59, 0.65), rgba(4, 47, 36, 0.85));
      border: 1.5px solid #10b981;
      box-shadow: 0 0 14px rgba(16, 185, 129, 0.35);
      color: #34d399;
    }
    .led-card.on strong { color: #ffffff; }
    .led-card.on small { color: #6ee7b7; }
    .info-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 9px 0;
      border-bottom: 1px solid rgba(51, 65, 85, 0.5);
      font-size: 13px;
      color: #cbd5e1;
    }
    .info-row:last-child { border-bottom: none; }
    .info-badge { padding: 3px 12px; border-radius: 20px; font-size: 12px; font-weight: 700; }
    .b-green { background: rgba(16, 185, 129, 0.15); border: 1px solid #10b981; color: #34d399; }
    .b-blue { background: rgba(56, 189, 248, 0.15); border: 1px solid #38bdf8; color: #7dd3fc; }
    .b-purple { background: rgba(192, 132, 252, 0.15); border: 1px solid #c084fc; color: #e9d5ff; }
    .footer { text-align: center; padding: 10px 0 4px; font-size: 12px; color: #64748b; }
    .footer strong { color: #38bdf8; }
  </style>
</head>
<body>
<div class="container">
  <div class="header">
    <div class="chip-badge">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#00f0ff" stroke-width="1.8">
        <rect x="6" y="6" width="12" height="12" rx="2"/>
        <path d="M9 1v3M15 1v3M9 20v3M15 20v3M20 9h3M20 15h3M1 9h3M1 15h3"/>
      </svg>
      <span>ESP32</span>
    </div>
    <div class="title-box">
      <h1>AMIR ECE</h1>
      <h2>12 Channel Smart LED Controller</h2>
      <p>Control &bull; Animate &bull; Innovate</p>
    </div>
    <div class="ap-badge">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#10b981" stroke-width="2.2">
        <path d="M5 12.55a11 11 0 0 1 14.08 0"/>
        <path d="M1.42 9a16 16 0 0 1 21.16 0"/>
        <path d="M8.53 16.11a6 6 0 0 1 6.95 0"/>
        <circle cx="12" cy="20" r="1" fill="#10b981"/>
      </svg>
      <div class="ap-text">
        <small>ESP32 AP</small>
        <strong>192.168.4.1</strong>
      </div>
    </div>
  </div>

  <div class="sliders-grid">
    <div class="slider-card cyan-border">
      <div class="slider-top">
        <div class="slider-title">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="#facc15" stroke="#facc15" stroke-width="2">
            <circle cx="12" cy="12" r="5"/>
            <path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/>
          </svg>
          <span>Brightness (PWM)</span>
        </div>
        <div class="val-pill-blue" id="bVal">100%</div>
      </div>
      <input type="range" class="cyan-slider" min="5" max="255" value="255" oninput="setBright(this.value)">
    </div>

    <div class="slider-card purple-border">
      <div class="slider-top">
        <div class="slider-title">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#38bdf8" stroke-width="2">
            <circle cx="12" cy="13" r="8"/>
            <path d="M12 9v4l2 2M9 2h6"/>
          </svg>
          <span>Animation Speed</span>
        </div>
        <div class="val-pill-purple" id="sVal">120 ms<span>(Medium)</span></div>
      </div>
      <input type="range" class="purple-slider" min="30" max="300" value="210" oninput="setSpeed(this.value)">
    </div>
  </div>

  <div class="panel">
    <div class="sec-header">&#10024; EFFECT MODES &#10024;</div>
    <div class="modes-grid">
      <button id="m0" class="mode-btn active" onclick="setMode(0)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M18 11V6a2 2 0 0 0-4 0v4M14 10V4a2 2 0 0 0-4 0v6M10 10.5V6a2 2 0 0 0-4 0v8"/>
          <path d="M18 8a2 2 0 1 1 4 0v6a8 8 0 0 1-8 8h-2c-2.8 0-4.5-.86-5.99-2.34l-3.6-3.6a2 2 0 0 1 2.83-2.82L7 15"/>
        </svg>
        <span>Manual</span>
      </button>
      <button id="m1" class="mode-btn" onclick="setMode(1)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#38bdf8" stroke-width="2.2">
          <polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>
        </svg>
        <span>All Blink</span>
      </button>
      <button id="m2" class="mode-btn" onclick="setMode(2)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#00f0ff" stroke-width="2.4">
          <polyline points="6 17 11 12 6 7"/><polyline points="12 17 17 12 12 7"/><polyline points="18 17 23 12 18 7"/>
        </svg>
        <span>12-Chaser</span>
      </button>
      <button id="m3" class="mode-btn" onclick="setMode(3)">
        <svg width="24" height="22" viewBox="0 0 28 24" fill="none" stroke-width="2">
          <path d="M4 16h7l-1-6a2.5 2.5 0 0 0-5 0l-1 6z" fill="#ef4444" stroke="#fca5a5"/>
          <path d="M17 16h7l-1-6a2.5 2.5 0 0 0-5 0l-1 6z" fill="#3b82f6" stroke="#93c5fd"/>
        </svg>
        <span>Police 6 + 6</span>
      </button>
      <button id="m4" class="mode-btn" onclick="setMode(4)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#38bdf8" stroke-width="2.4">
          <path d="M2 12c2.5-6 6.5-6 9 0s6.5 6 9 0"/>
        </svg>
        <span>Breathing</span>
      </button>
      <button id="m5" class="mode-btn" onclick="setMode(5)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#00f0ff" stroke-width="2.2">
          <path d="M12 3v18M3 12h18M8 7l4-4 4 4M8 17l4 4 4-4"/>
        </svg>
        <span>Center-Out</span>
      </button>
      <button id="m6" class="mode-btn off-card" onclick="setMode(6)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#f87171" stroke-width="2.4">
          <path d="M18.36 6.64a9 9 0 1 1-12.73 0"/>
          <line x1="12" y1="2" x2="12" y2="12"/>
        </svg>
        <span>ALL LEDS OFF</span>
      </button>
    </div>
  </div>

  <div class="bottom-grid">
    <div class="panel" style="margin-bottom:0;">
      <div class="panel-title">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="#facc15" stroke="#facc15" stroke-width="2">
          <path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-4 12.7V17h8v-2.3A7 7 0 0 0 12 2z"/>
        </svg>
        <span>INDIVIDUAL LED CONTROL (1 - 12)</span>
      </div>
      <div class="leds-grid" id="ledGrid"></div>
    </div>

    <div class="panel" style="margin-bottom:0;">
      <div class="panel-title">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#38bdf8" stroke-width="2.2">
          <circle cx="12" cy="12" r="10"/>
          <line x1="12" y1="16" x2="12" y2="12"/>
          <line x1="12" y1="8" x2="12.01" y2="8"/>
        </svg>
        <span>System Info</span>
      </div>
      <div class="info-row"><span>Mode</span><span class="info-badge b-green" id="infoMode">Manual</span></div>
      <div class="info-row"><span>Brightness</span><span class="info-badge b-blue" id="infoBright">100 %</span></div>
      <div class="info-row"><span>Speed</span><span class="info-badge b-purple" id="infoSpeed">120 ms</span></div>
      <div class="info-row"><span>LEDs ON</span><span class="info-badge b-green" id="infoCount">12 / 12</span></div>
    </div>
  </div>

  <div class="footer">
    <strong>AMIR ECE</strong> &bull; ESP32 IoT Project<br>
    Smart Control Panel | 192.168.4.1
  </div>
</div>

<script>
  const modeNames = ["Manual", "All Blink", "12-Chaser", "Police 6+6", "Breathing", "Center-Out", "All OFF"];
  let ledStates = Array(12).fill(true);
  let currentMode = 0;
  let lastFetch = 0;

  const grid = document.getElementById('ledGrid');
  for (let i = 0; i < 12; i++) {
    grid.innerHTML += `
      <div id="l${i}" class="led-card on" onclick="togLed(${i})">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="1.5">
          <path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-4 12.7V17h8v-2.3A7 7 0 0 0 12 2z"/>
        </svg>
        <strong>LED ${i+1}</strong>
        <small id="ls${i}">ON</small>
      </div>`;
  }

  function updateSystemInfo() {
    document.getElementById('infoMode').innerText = modeNames[currentMode];
    let activeCount = (currentMode === 6) ? 0 : (currentMode === 0 ? ledStates.filter(Boolean).length : 12);
    document.getElementById('infoCount').innerText = `${activeCount} / 12`;
  }

  function setMode(m) {
    currentMode = m;
    for (let i = 0; i <= 6; i++) document.getElementById('m' + i).classList.remove('active');
    document.getElementById('m' + m).classList.add('active');
    for (let i = 0; i < 12; i++) {
      let isOn = (m === 6) ? false : (m === 0 ? ledStates[i] : true);
      document.getElementById('l' + i).classList.toggle('on', isOn);
      document.getElementById('ls' + i).innerText = isOn ? 'ON' : 'OFF';
    }
    updateSystemInfo();
    fetch('/mode?m=' + m);
  }

  function setBright(v) {
    let pct = Math.round((v / 255) * 100);
    document.getElementById('bVal').innerText = pct + '%';
    document.getElementById('infoBright').innerText = pct + ' %';
    let now = Date.now();
    if (now - lastFetch > 40 || v == 255 || v == 5) {
      lastFetch = now;
      fetch('/bright?v=' + v);
    }
  }

  function setSpeed(v) {
    let sp = 330 - v;
    let tag = sp < 95 ? '(Fast)' : (sp < 210 ? '(Medium)' : '(Slow)');
    document.getElementById('sVal').innerHTML = `${sp} ms<span>${tag}</span>`;
    document.getElementById('infoSpeed').innerText = sp + ' ms';
    let now = Date.now();
    if (now - lastFetch > 40) {
      lastFetch = now;
      fetch('/speed?v=' + sp);
    }
  }

  function togLed(idx) {
    ledStates[idx] = !ledStates[idx];
    if (currentMode !== 0) {
      currentMode = 0;
      for (let i = 0; i <= 6; i++) document.getElementById('m' + i).classList.remove('active');
      document.getElementById('m0').classList.add('active');
      fetch('/mode?m=0');
    }
    for (let i = 0; i < 12; i++) {
      document.getElementById('l' + i).classList.toggle('on', ledStates[i]);
      document.getElementById('ls' + i).innerText = ledStates[i] ? 'ON' : 'OFF';
    }
    updateSystemInfo();
    fetch('/led?i=' + idx);
  }
</script>
</body>
</html>
)rawliteral";

void sendUI() {
  server.send_P(200, "text/html", htmlPage);
}

void setup() {
  Serial.begin(115200);
  for (int i = 0; i < 12; i++) {
    pinMode(ledPins[i], OUTPUT);
    analogWrite(ledPins[i], 255);
  }

  WiFi.mode(WIFI_AP);
  WiFi.softAP(ssid, password);
  delay(200);
  Serial.print("AP IP: ");
  Serial.println(WiFi.softAPIP()); // 192.168.4.1

  dnsServer.start(53, "*", WiFi.softAPIP());

  server.on("/", sendUI);
  server.onNotFound(sendUI); // Auto-opens UI on captive portal popup

  server.on("/mode", []() {
    if (server.hasArg("m")) {
      mode = server.arg("m").toInt();
      stepIndex = 0;
      chaseDir = 1;
      needUpdate = true;
    }
    server.send(200, "text/plain", "OK");
  });
  server.on("/bright", []() {
    if (server.hasArg("v")) {
      brightness = server.arg("v").toInt();
      needUpdate = true;
    }
    server.send(200, "text/plain", "OK");
  });
  server.on("/speed", []() {
    if (server.hasArg("v")) {
      speedMs = server.arg("v").toInt();
    }
    server.send(200, "text/plain", "OK");
  });
  server.on("/led", []() {
    if (server.hasArg("i")) {
      int idx = server.arg("i").toInt();
      if (idx >= 0 && idx < 12) {
        manualState[idx] = !manualState[idx];
        needUpdate = true;
      }
    }
    server.send(200, "text/plain", "OK");
  });

  server.begin();
}

void loop() {
  dnsServer.processNextRequest();
  server.handleClient();
  unsigned long now = millis();

  if (mode == 0) {
    if (needUpdate) {
      needUpdate = false;
      for (int i = 0; i < 12; i++) analogWrite(ledPins[i], manualState[i] ? brightness : 0);
    }
  }
  else if (mode == 6) {
    if (needUpdate) {
      needUpdate = false;
      for (int i = 0; i < 12; i++) analogWrite(ledPins[i], 0);
    }
  }
  else if (mode == 1) {
    if (now - prevMillis >= speedMs) {
      prevMillis = now;
      stepIndex = !stepIndex;
      for (int i = 0; i < 12; i++) analogWrite(ledPins[i], stepIndex ? brightness : 0);
    }
  }
  else if (mode == 2) {
    if (now - prevMillis >= (speedMs / 2)) {
      prevMillis = now;
      for (int i = 0; i < 12; i++) analogWrite(ledPins[i], (i == stepIndex) ? brightness : 0);
      stepIndex += chaseDir;
      if (stepIndex >= 11) chaseDir = -1;
      if (stepIndex <= 0) chaseDir = 1;
    }
  }
  else if (mode == 3) {
    if (now - prevMillis >= (speedMs / 2)) {
      prevMillis = now;
      stepIndex = (stepIndex + 1) % 12;
      bool leftOn = (stepIndex < 6 && stepIndex % 2 == 0);
      bool rightOn = (stepIndex >= 6 && stepIndex % 2 == 0);
      for (int i = 0; i < 6; i++) analogWrite(ledPins[i], leftOn ? brightness : 0);
      for (int i = 6; i < 12; i++) analogWrite(ledPins[i], rightOn ? brightness : 0);
    }
  }
  else if (mode == 4) {
    if (now - prevMillis >= (speedMs / 10 + 5)) {
      prevMillis = now;
      waveVal += waveDir;
      if (waveVal >= brightness) { waveVal = brightness; waveDir = -5; }
      if (waveVal <= 0) { waveVal = 0; waveDir = 5; }
      for (int i = 0; i < 12; i++) analogWrite(ledPins[i], waveVal);
    }
  }
  else if (mode == 5) {
    if (now - prevMillis >= speedMs) {
      prevMillis = now;
      for (int i = 0; i < 12; i++) analogWrite(ledPins[i], 0);
      analogWrite(ledPins[5 - stepIndex], brightness);
      analogWrite(ledPins[6 + stepIndex], brightness);
      stepIndex = (stepIndex + 1) % 6;
    }
  }
}ding WbeControlLed.ino…]()



