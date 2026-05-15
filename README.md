# Surya-Shakti ☀️  
### AI-Powered Solar Monitoring & Energy Intelligence Platform

Surya-Shakti  is a smart Android application designed for rooftop solar panel owners in India. The app combines **real-time solar monitoring**, **financial tracking**, and **Google Gemini AI-powered insights** to help users maximize energy savings and monitor their solar systems directly from their smartphones.

---

## 🚀 Features

### 🔐 Authentication
- Google Sign-In using Firebase Authentication
- Secure user profile management
- Stores:
  - Solar panel capacity (kWp)
  - Location
  - Electricity tariff rate

---

### 📊 Real-Time Dashboard
Monitor your solar system live with:
- Current solar generation (kW)
- Total energy generated today (kWh)
- Power consumption
- Net export to the grid
- Panel temperature & voltage
- Daily savings in INR

Dashboard updates automatically every 60 seconds.

---

### 🤖 Gemini AI Assistant
Powered by Google's Gemini API.

Ask questions in natural language:
- “How much did I save this week?”
- “Why is my output low today?”
- “Will tomorrow be a good solar day?”

The AI analyzes:
- Real-time solar data
- Weather conditions
- Historical generation patterns

Supports both **English** and **Hindi** conversations.

---

### 🚨 Smart Alerts & Fault Detection
The app continuously monitors panel performance.

If energy generation drops unexpectedly:
- Push notification is sent via Firebase Cloud Messaging
- Issue is highlighted inside the app
- AI suggests possible causes:
  - Shading
  - Inverter fault
  - Panel degradation

---

### 💰 Financial Tracker
Automatically calculates:
- Units saved (kWh)
- Money saved (INR)
- CO₂ emissions offset
- Solar installation payback progress

Export monthly reports as:
- PDF
- CSV

---

### 📈 Energy Analytics
Interactive charts for:
- Daily generation vs consumption
- Weekly & monthly trends
- Grid export analysis

Built using:
- MPAndroidChart
- Vico Charts

---

### 🌦 Weather-Based Solar Forecasting
- Live weather data using OpenWeatherMap API
- Gemini AI predicts next-day solar generation
- Helps users plan energy usage more efficiently

---

### ⚙️ Device & Settings Management
Configure:
- Inverter brand
- Panel capacity
- Tariff rates
- Location

Supports inverter pairing via:
- OAuth API
- Wi-Fi
- Bluetooth

Compatible with:
- Fronius
- SolarEdge
- Growatt

---

# 🛠 Tech Stack

## 📱 Android Frontend
- Kotlin
- Jetpack Compose
- Material Design 3

---

## 🏗 Architecture
- MVVM Architecture
- Clean Architecture
- Hilt Dependency Injection

---

## 🤖 AI Integration
- Google Gemini API
- generative-ai-android SDK

Used for:
- AI chat assistant
- Fault explanations
- Solar forecasting

---

## ☁️ Backend & Cloud
### Firebase Services
- Firebase Authentication
- Firebase Firestore
- Firebase Cloud Messaging
- Firebase Cloud Functions

---

## 💾 Local Storage
- Room Database
- DataStore Preferences

Supports offline functionality.

---

## 🌐 Networking
- Retrofit 2
- OkHttp
- Kotlin Coroutines

---

# 🔥 Key Technical Highlights

## ⚡ Real-Time Sync
Firestore snapshot listeners update UI instantly.

---

## 📴 Offline Mode
Cached data available even without internet connection.

---

## 🔄 Background Sync
WorkManager polls inverter data every 60 seconds while optimizing battery usage.

---

## 🔒 Security
- OAuth 2.0 authentication
- AES-256 encryption
- HTTPS-only communication

---

## 🚀 Performance
- Dashboard loads within 2 seconds on 4G
- Gemini AI responses under 3 seconds

---

# 🎯 Why Surya-Shakti is Unique

Traditional solar apps only display numbers.

Surya-Shakti acts like a complete **AI Energy Advisor** by:
- Understanding user-specific solar data
- Giving intelligent recommendations
- Explaining performance drops
- Forecasting future generation
- Helping maximize solar savings

---

# 📌 Future Enhancements
Planned features include:
- Multi-site solar monitoring
- Google Assistant integration
- Net-metering integration
- Gamification & achievements
- Home screen widgets
- Google Play Store deployment

---
