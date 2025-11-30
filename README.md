# Temperature Monitoring & Delivery Management System  
Flutter Applications + FastAPI Backend

This repository contains a complete system for temperature monitoring of sensors and managing deliveries.  
It includes three Flutter applications and a FastAPI backend.

---

## 📦 Project Structure

```
/backend/                – FastAPI server  
/driver_app/             – Flutter app for drivers  
/receiver_app/           – Flutter app for receivers  
/dispatcher_app/         – Flutter app for dispatchers  
```

---

## 🚀 Features

### Backend (FastAPI)
- User authentication & roles (Admin, Driver, Receiver, Dispatcher)
- Delivery management (creation, update, status tracking)
- Temperature sensor data collection
- WebSocket real-time updates
- SQLite + SQLAlchemy Async ORM
- Swagger/OpenAPI auto-documentation

### Flutter Apps
**Driver App**
- View assigned deliveries  
- Update delivery status (pending → in_transit → delivered)

**Receiver App**
- Confirm delivered goods  
- View temperature conditions

**Dispatcher App**
- Monitor all deliveries
- Real-time temperature monitoring
- Alerts when temperature exceeds threshold

---

## 🧩 Prerequisites

### Backend
- Python 3.10+
- pip
- (Optional) virtualenv

### Flutter Apps
- Flutter SDK 3.0+
- Android Studio or VS Code with Dart/Flutter plugins
- Android/iOS device or emulator

---

## 🔧 Backend Installation & Run

### 1. Create virtual environment
```bash
cd backend
python -m venv .venv
source .venv/bin/activate       # Linux / macOS
.venv\Scripts\activate          # Windows
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the server
```bash
cd src
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

### 4. API Documentation
Swagger UI will be available at:  
**http://127.0.0.1:8000/docs**

Default credentials:
```
username: admin
password: admin
```

---

## 📱 Running Flutter Apps

### 1. Install dependencies
```bash
flutter pub get
```

### 2. Configure API URL  
In each app, edit:

```
lib/services/api_service.dart
```

Set your backend URL:

```dart
static const String baseUrl = 'http://your-ip:8000/api';
```

### 3. Run each app

**Driver App**
```bash
cd driver_app
flutter run
```

**Receiver App**
```bash
cd receiver_app
flutter run
```

**Dispatcher App**
```bash
cd dispatcher_app
flutter run
```

---

## 🛠 Configuration

Environment variables are stored in `backend/.env`:

```
DB_PATH=db.sqlite3
SECRET_KEY=SECRET
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
```

---

## 📝 License
MIT
