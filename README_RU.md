# Система мониторинга температуры и управления доставками  
Flutter-приложения + FastAPI-бэкенд

Данный репозиторий содержит полную систему мониторинга температурных сенсоров и управления доставками.  
В состав входят три Flutter-приложения и FastAPI-бэкенд.

---

## 📦 Структура проекта

```
/backend/                – FastAPI сервер  
/driver_app/             – Flutter-приложение для водителей  
/receiver_app/           – Flutter-приложение для приемщиков  
/dispatcher_app/         – Flutter-приложение для диспетчеров  
```

---

## 🚀 Возможности

### Backend (FastAPI)
- Аутентификация пользователей и роли  
- Управление доставками  
- Прием и хранение данных сенсоров  
- WebSocket-оповещения  
- SQLite + SQLAlchemy Async ORM  
- Автоматическая документация Swagger/OpenAPI  

### Flutter-приложения

**Driver App**
- Список назначенных доставок  
- Обновление статуса доставки  

**Receiver App**
- Подтверждение полученных доставок  
- Просмотр температурных данных  

**Dispatcher App**
- Мониторинг всех доставок  
- Контроль температур в реальном времени  
- Алерты при превышении порога  

---

## 🧩 Предварительные требования

### Бэкенд:
- Python 3.10+
- pip
- (необязательно) virtualenv

### Flutter:
- Flutter SDK 3.0+
- Android Studio или VS Code
- Эмулятор или физическое устройство

---

## 🔧 Установка и запуск Backend

### 1. Создать виртуальное окружение
```bash
cd backend
python -m venv .venv
source .venv/bin/activate       # Linux / macOS
.venv\Scripts\activate          # Windows
```

### 2. Установить зависимости
```bash
pip install -r requirements.txt
```

### 3. Запустить сервер
```bash
cd src
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

### 4. Документация API
После запуска Swagger UI будет доступен по адресу:  
**http://127.0.0.1:8000/docs**

Данные для входа:
```
username: admin
password: admin
```

---

## 📱 Запуск Flutter-приложений

### 1. Установка зависимостей
```bash
flutter pub get
```

### 2. Настройка API URL

В каждом приложении изменить файл:

```
lib/services/api_service.dart
```

Установить адрес backend:

```dart
static const String baseUrl = 'http://your-ip:8000/api';
```

### 3. Запуск приложений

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

## 🛠 Конфигурация

Файл переменных окружения `backend/.env`:

```
DB_PATH=db.sqlite3
SECRET_KEY=SECRET
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
```

---

## 📝 Лицензия
MIT
