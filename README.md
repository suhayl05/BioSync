# 🧬 BioSync V2 — Health Intelligence Platform

BioSync is an Android health monitoring app powered by a Raspberry Pi 5, real-time environmental sensors, and a Machine Learning Vitality Index engine.

---

## ✨ Features
- **ML Vitality Index** — Random Forest model predicts your daily readiness score from biometrics + environment
- **Live Sensor Dashboard** — Temperature, Humidity, CO2, and Lux from your room in real-time
- **Supabase Cloud Sync** — Sensor readings logged to the cloud every 5 minutes
- **Google Health Connect** — Steps, Sleep, Heart Rate, and SpO2 pulled automatically
- **AI Nutrition Scanner** — GPT-4o-mini powered meal analysis from photos
- **Tailscale Support** — Connect to your Pi from anywhere in the world

---

## 🏗️ Architecture

```
Phone App (Android/Capacitor)
        │
        ├── GET /sensors       ← Live room environment
        ├── POST /predict      ← ML Vitality Index (Random Forest)
        └── POST /score        ← Push score to OLED display
                │
        Raspberry Pi 5 (pi_sensor_server.py)
                │
        MQTT (Mosquitto Broker)
                │
        biosync_daemon.py (DHT22 · MQ-135 · LDR sensors)
```

---

## 🚀 Setup Guide

### 1. Clone the Repo
```bash
git clone https://github.com/suhayl05/BioSync.git
cd BioSync
```

### 2. Configure API Keys
```bash
cp www/js/config.example.js www/js/config.js
```
Edit `www/js/config.js` and fill in your **Supabase URL and Anon Key** from [app.supabase.com](https://app.supabase.com).

Also copy `.env.example` to `.env` and fill in your Google OAuth and OpenAI keys.

### 3. Install Node.js Dependencies
```bash
npm install
```

### 4. Set up the Raspberry Pi Server
On your Raspberry Pi, install Python dependencies:
```bash
pip3 install flask joblib scikit-learn numpy pandas paho-mqtt --break-system-packages
```

Copy the ML model files to your Pi (not included in Git due to size):
```bash
scp -r ML/ pi5@<your-pi-ip>:/home/pi5/ML
```

Start the intelligence server:
```bash
python3 pi_sensor_server.py
```

### 5. Build the Android App
```bash
npx cap sync android
cd android && ./gradlew assembleDebug
```
The APK will be at `android/app/build/outputs/apk/debug/app-debug.apk`.

---

## ⚙️ Auto-Start on Raspberry Pi (systemd)

Two services manage the backend automatically at boot:

| Service | Script | Role |
|---------|--------|------|
| `biosync.service` | `pi_sensor_server.py` | ML Intelligence Server |
| `biosync-sensors.service` | `biosync_daemon.py` | Hardware Sensor Reader |

---

## 📁 Project Structure

```
BioSync/
├── www/                  # Frontend (Capacitor Web App)
│   ├── index.html
│   └── js/
│       ├── app.js        # Main application logic
│       └── config.example.js  # API key template
├── android/              # Native Android wrapper
├── ML/                   # ML model artifacts (not in Git)
│   ├── biosync_production_model.pkl
│   └── biosync_scaler.pkl
├── pi_sensor_server.py   # Raspberry Pi Flask + ML server
├── biosync_daemon.py     # Hardware sensor reader (MQTT)
└── requirements.txt      # Python dependencies
```

---

## 🔐 Environment Variables

Copy `.env.example` to `.env` and fill in:
```
SUPABASE_URL=
SUPABASE_ANON_KEY=
OPENAI_API_KEY=
GOOGLE_FIT_CLIENT_ID=
GOOGLE_FIT_CLIENT_SECRET=
```

---

## 📄 License
MIT
