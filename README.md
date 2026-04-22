# 📡 Home Automation Using IOT 

## 📌 Overview
This project controls home appliances using SMS commands via a GSM module (SIM800/900) using Embedded C.

## 🚀 Features
- SMS-based control
- No internet required
- Password protection
- Multiple device control
- Confirmation SMS

## 🛠️ Tech Stack
- Embedded C (Arduino)
- GSM Module (SIM800/SIM900)
- Arduino Uno

## ⚙️ Hardware Required
- Arduino Uno
- GSM Module
- Relay Module (2-channel)
- SIM Card

## 🔐 Security
Commands require password:
Example: 1234ON1

## 📱 Commands
| Command | Action |
|--------|--------|
| 1234ON1 | Device 1 ON |
| 1234OFF1 | Device 1 OFF |
| 1234ON2 | Device 2 ON |
| 1234OFF2 | Device 2 OFF |

## 🧠 Working
1. GSM receives SMS
2. Arduino reads via serial
3. Verifies password
4. Executes command
5. Sends confirmation SMS

## ▶️ Setup Instructions
1. Insert SIM card
2. Upload code
3. Replace phone number
4. Power system
5. Send SMS commands

## 📈 Future Scope
- Mobile App Integration
- Voice Control
- Sensor Automation
- IoT Cloud Integration

## 👨‍💻 Author
Chitra Shriyansh
