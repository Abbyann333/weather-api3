[README.mdwapi.md](https://github.com/user-attachments/files/23515032/README.mdwapi.md)# weather-api3
Simple weather API
[Uplo# Weather API

A simple Flask-based weather API that proxies requests to OpenWeatherMap.

## Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set environment variable
```bash
export OPENWEATHER_API_KEY="your_api_key_here"
```

Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).

### 3. Run the server

**Development:**
```bash
python3 app.py
```

**Production (with Gunicorn):**
```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

## API Endpoints

### GET `/`
Returns a welcome message.

**Example:**
```bash
curl http://localhost:5000/
```

### GET `/weather?city=CityName`
Returns current weather for the specified city.

**Parameters:**
- `city` (required): City name (max 100 characters)

**Example:**
```bash
curl http://localhost:5000/weather?city=London
```

**Response:**
```json
{
  "city": "London",
  "temperature": 15.2,
  "description": "partly cloudy",
  "humidity": 65,
  "wind_speed": 3.5
}
```

**Error Response (missing city):**
```json
{
  "error": "Please provide a city name with ?city=CityName"
}
```

## Features

- ✅ Fail-fast on missing API key
- ✅ Input validation and sanitization
- ✅ Request timeout (5 seconds)
- ✅ Comprehensive error handling
- ✅ Proper HTTP status codes
- ✅ Logging for debugging
- ✅ Security: uses `requests` lib to safely URL-encode parameters
ading README.mdwapi.md…]()
