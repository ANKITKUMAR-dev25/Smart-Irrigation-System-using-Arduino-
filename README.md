# 🌱 Smart Irrigation System using Arduino

> Automating irrigation to save water, time, and effort 🚿⚡

---

## 📌 Overview

The **Smart Irrigation System using Arduino** is an automated solution designed to optimize water usage in agriculture and gardening. It uses a soil moisture sensor to monitor soil conditions and automatically controls water flow through a pump.

This project helps:

* 💧 Reduce water wastage
* 🌿 Improve plant health
* 🤖 Minimize manual intervention

---

## 🚀 Features

* 🌡️ Real-time soil moisture monitoring
* 💦 Automatic water pump control
* 🔌 Low power consumption
* 🛠️ Easy to build and affordable
* 📊 Scalable for large farms

---

## 🧰 Components Required

* Arduino Uno / Nano
* Soil Moisture Sensor
* Relay Module
* Water Pump
* Jumper Wires
* Power Supply
* Breadboard (optional)

---

## ⚙️ Working Principle

1. The soil moisture sensor reads moisture levels in the soil.
2. Data is sent to the Arduino.
3. If soil is dry → Pump turns ON 💧
4. If soil is wet → Pump turns OFF ❌

---

## 💻 Arduino Code

```cpp
int sensorPin = A0;
int relayPin = 7;
int sensorValue = 0;

void setup() {
  pinMode(relayPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);

  if(sensorValue > 600) {
    digitalWrite(relayPin, LOW);  // Pump ON
  } else {
    digitalWrite(relayPin, HIGH); // Pump OFF
  }

  delay(1000);
}
```


# 📈 Future Improvements

* 📱 Mobile app integration (IoT)
* ☁️ Cloud data monitoring
* 🌦️ Weather-based irrigation
* 🌍 AI-based smart farming

---

## 🙌 Acknowledgements

* Arduino Community
* Open-source contributors

---

## ⭐ Show Your Support

If you like this project, give it a ⭐ on GitHub and share it!


