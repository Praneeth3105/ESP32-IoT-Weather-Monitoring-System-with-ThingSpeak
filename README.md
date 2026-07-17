# 🌦 ESP32 IoT Weather Monitoring System with ThingSpeak

An Internet of Things (IoT) project that monitors **temperature** and **humidity** using a DHT22 sensor connected to an ESP32. The collected data is displayed on a 16x2 I2C LCD and uploaded to the ThingSpeak Cloud Platform over WiFi for real-time remote monitoring.

This project is simulated using the Wokwi IoT Simulator and demonstrates cloud-connected IoT applications.

---

# 🚀 Features

- ESP32-based IoT application
- DHT22 Temperature & Humidity Sensor
- 16x2 I2C LCD Display
- WiFi Connectivity
- ThingSpeak Cloud Integration
- Real-Time Data Upload
- Serial Monitor Logging
- Automatic Reconnection to WiFi
- Cloud Dashboard Monitoring

---

# 🛠 Technologies Used

- ESP32
- Arduino IDE
- Embedded C++
- Wokwi Simulator
- ThingSpeak Cloud
- HTTP Client
- WiFi Library
- DHT22 Sensor

---

# 📂 Repository Structure

```
ESP32-IoT-Weather-Monitoring-System/
│
├── sketch.ino
├── diagram.json
├── README.md
├── libraries.txt

```

---

# 🔧 Components Used

- ESP32 Dev Module
- DHT22 Temperature & Humidity Sensor
- 16x2 LCD with I2C Module
- WiFi Network
- ThingSpeak Cloud Platform

---

# 🌐 Project Workflow

```
DHT22 Sensor
      │
      ▼
    ESP32
      │
      ▼
Display Values on LCD
      │
      ▼
Connect to WiFi
      │
      ▼
Send Data using HTTP
      │
      ▼
ThingSpeak Cloud
      │
      ▼
Visualize Temperature & Humidity Charts
```

---

# ▶ How to Run the Project

## Step 1

Clone this repository.

```bash
git clone https://github.com/your-username/ESP32-IoT-Weather-Monitoring-System.git
```

---

## Step 2

Open the project in the Wokwi Simulator.

---

## Step 3

Create a free ThingSpeak account.

https://thingspeak.com

---

## Step 4

Create a New Channel.

Create two fields.

Field 1

Temperature

Field 2

Humidity

---

## Step 5

Copy your Write API Key.

Replace

```cpp
String apiKey = "YOUR_THINGSPEAK_API_KEY";
```

with your own key.

---

## Step 6

Run the simulation.

---

## Step 7

Open the Serial Monitor.

Observe:

- WiFi Connection
- Sensor Values
- Upload Status

---

## Step 8

Open your ThingSpeak Channel.

Observe live graphs of

- Temperature
- Humidity

---

# 📸 Output

Include screenshots of

- ESP32 Circuit
- LCD Output
- Serial Monitor
- ThingSpeak Dashboard
- Wokwi Simulation

---

# 📈 Sample Dashboard

Temperature Graph

Humidity Graph

Real-Time Cloud Monitoring

---

# 📚 Learning Outcomes

This project demonstrates

- IoT Fundamentals
- ESP32 Programming
- Sensor Interfacing
- WiFi Communication
- Cloud Computing
- HTTP Requests
- LCD Interfacing
- Embedded Systems
- ThingSpeak Integration

---

# 🚀 Future Improvements

- Email Alerts
- Telegram Notifications
- Blynk Integration
- MQTT Protocol
- Firebase Database
- Mobile App Dashboard
- OLED Display
- Data Logging using SD Card

---
