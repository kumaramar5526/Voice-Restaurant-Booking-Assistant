# **Voice Restaurant Booking Assistant**

A complete **voice-controlled restaurant booking system** integrating Speech Recognition, Weather Intelligence, and MongoDB storage. Built using clean, dependency-free frontend code and a robust Node.js backend.

---

## 🚀 **Overview**

This project implements a fully functional, end-to-end **Voice Booking Flow**, including:

- Natural voice conversation  
- Smart date understanding (no external libraries required)  
- Automatic reprompts and error handling  
- Real-time weather lookup  
- Database-backed booking creation  
- Clean frontend UI with logs  
- Manual booking mode  

---

## 🧩 **Tech Stack**

### **Frontend**
- Pure **HTML / CSS / JavaScript**
- **SpeechRecognition API** (STT)
- **SpeechSynthesis API** (TTS)
- Custom **date parsing**
- Log panel + manual booking form
- No external JS libraries

### **Backend**
- **Node.js + Express**
- **MongoDB + Mongoose**
- **UUID-based booking IDs**
- **OpenWeather API**
- Weather-based indoor/outdoor suggestion

---

## ✨ **Features**

### 🎤 Voice Assistant:
- Collects:
  - Name  
  - Guest count  
  - Booking date  
  - Time  
  - Cuisine  
  - Special requests  
  - City  
- Smart natural language date parsing  
- Reprompts when unclear  
- Voice confirmation at the end  

### 🗄 Backend:
- REST API: `/api/bookings`
- Validates and stores booking data  
- Integrates with OpenWeather  
- Computes seating preference  
- Returns full booking object  

### 💻 Frontend:
- Start/Stop voice flow  
- Logs panel showing TTS, STT, API steps  
- Manual booking form for testing  
- Fully dependency-free  

---

## 📦 **Project Structure**

```
voice-booking/
│
├── backend/
│   ├── server.js
│   ├── models/Booking.js
│   ├── routes/bookingRoutes.js
│   ├── package.json
│   └── .env
│
└── frontend/
    └── index.html
```

---

## ⚙️ **Setup Instructions**

### **1️⃣ Backend Installation**

```bash
cd backend
npm install
npm run dev
```

Server runs on:

```
http://localhost:5000
```

---

### **2️⃣ Backend `.env` File**

Create `/backend/.env`:

```
PORT=5000
MONGODB_URI=your_mongodb_uri_here
OPENWEATHER_API_KEY=your_openweather_api_key_here
DEFAULT_LOCATION=Delhi
```

---

### **3️⃣ Run the Frontend**

Open in Chrome or Edge:

```
frontend/index.html
```

(Voice APIs require these browsers.)

---

## 🧪 **Voice Flow Example**

1. “Hello, may I have your name?”
2. “How many guests?”
3. “Please tell me the booking date.”
4. “What time would you prefer?”
5. “Which cuisine?”
6. “Any special requests?”
7. “Which city is this booking for?”
8. Weather is checked automatically
9. Assistant confirms booking

---

## 🎯 **API Response Example**

```json
{
  "success": true,
  "booking": {
    "bookingId": "8408f934-41e1-47c9-9b01-d4443ef4734e",
    "customerName": "Amarjeet",
    "numberOfGuests": 4,
    "bookingDate": "2025-12-03T00:00:00.000Z",
    "bookingTime": "19:00",
    "cuisinePreference": "Chinese",
    "specialRequests": "",
    "location": "Delhi",
    "seatingPreference": "indoor"
  }
}
```

---

## ✔️ **What This Project Demonstrates**

- Voice UI engineering  
- Backend API design  
- Clean data validation  
- Practical weather API integration  
- MongoDB modeling  
- Fully working conversational flow  
- Error handling and fallbacks  
- Clean code suitable for internship submission  

---

