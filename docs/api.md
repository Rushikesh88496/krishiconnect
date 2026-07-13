# API Reference

Base URL: `http://localhost:8501`

All API endpoints accept and return JSON unless otherwise noted.

---

## Advisory

### POST `/api/get_advice`

Submit a multimodal advisory query (text, image, and/or voice).

**Request Body:**

```json
{
  "query": "banana leaves are drying up",
  "location": "Pune",
  "crop": "banana",
  "language": "English",
  "image_base64": "data:image/jpeg;base64,...",
  "audio_base64": "data:audio/webm;base64,..."
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `query` | string | At least one of query/image/audio | Text question |
| `location` | string | No | City or district name for weather context |
| `crop` | string | No | Crop type (e.g., rice, wheat, banana) |
| `language` | string | No | `"English"` or `"Hindi"` (default: English) |
| `image_base64` | string | No | Base64-encoded image (data URL or raw) |
| `audio_base64` | string | No | Base64-encoded audio (data URL or raw) |

**Response (200):**

```json
{
  "ok": true,
  "session_id": "a1b2c3d4e5f6g7h8",
  "answer": "AI-generated advisory response...",
  "image_preview": "/static/uploads/a1b2c3d4e5f6g7h8_img.jpg"
}
```

**Response (400):**

```json
{
  "ok": false,
  "error": "Please send a question, or an image/audio for analysis."
}
```

---

### POST `/api/chat`

Send a chatbot message with optional session context.

**Request Body:**

```json
{
  "message": "what pesticides should I use?",
  "session_id": "a1b2c3d4e5f6g7h8",
  "language": "English"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | string | Yes | User message |
| `session_id` | string | No | Advisory session ID for context |
| `language` | string | No | `"English"` or `"Hindi"` |

**Response (200):**

```json
{
  "ok": true,
  "answer": "Based on your previous advice..."
}
```

---

### POST `/api/transcribe_local`

Transcribe an audio file using local Whisper model.

**Request:** `multipart/form-data`

| Field | Type | Required | Description |
|---|---|---|---|
| `audio` | file | Yes | Audio file (webm, wav, mp3, etc.) |

**Response (200):**

```json
{
  "ok": true,
  "text": "transcribed text here"
}
```

---

## Weather

### POST `/api/fetch_weather`

Fetch and interpret weather data for a location.

**Request Body:**

```json
{
  "location": "Delhi",
  "language": "English"
}
```

**Response (200):**

```json
{
  "ok": true,
  "message": "ALERT: heat | Location: Delhi | Temp: 38°C ...",
  "raw": { "..." : "OpenWeatherMap raw JSON" },
  "interp": {
    "temp": 38,
    "feels_like": 40,
    "humidity": 45,
    "wind_speed": 3.5,
    "rain_1h": 0,
    "weather_desc": "clear sky",
    "triggers": ["heat"]
  }
}
```

**Weather triggers:** `heat` (>=35C), `frost` (<=2C), `heavy_rain` (>=10mm/h), `high_wind` (>=10m/s).

---

## Programs & Schemes

### GET `/api/list_categories`

List available program categories.

**Response (200):**

```json
{
  "ok": true,
  "categories": ["Loans", "Insurance", "Mechanization", "Policies & Subsidies", "Other"]
}
```

### POST `/api/list_programs`

List programs by category and language.

**Request Body:**

```json
{
  "language": "English",
  "category": "Insurance"
}
```

**Response (200):**

```json
{
  "ok": true,
  "programs": [
    {
      "id": "pmfby",
      "title": "pmfby",
      "excerpt": "Pradhan Mantri Fasal Bima Yojana (PMFBY) ...",
      "text": "Full document text...",
      "source": "/path/to/kb/programs/pmfby.txt"
    }
  ]
}
```

### POST `/api/programs_query`

AI-powered Q&A on selected program documents.

**Request Body:**

```json
{
  "docs": ["pmfby", "kcc"],
  "question": "How do I apply for crop insurance?",
  "language": "English"
}
```

**Response (200):**

```json
{
  "ok": true,
  "answer": "To apply for PMFBY crop insurance..."
}
```

---

## Tools

### POST `/api/fertilizer_calc`

Calculate NPK fertilizer requirements.

**Request Body:**

```json
{
  "crop": "rice",
  "area": 2.5,
  "unit": "hectare"
}
```

| Unit | Conversion |
|---|---|
| `hectare` | 1 ha = 1.0 |
| `acres` | 1 acre = 0.404686 ha |
| `cents` | 1 cent = 0.00404686 ha |
| `kand` | 1 kand = 0.4 ha |

**Response (200):**

```json
{
  "ok": true,
  "result": {
    "N": 300,
    "P2O5": 150,
    "K2O": 100
  }
}
```

### GET `/api/crop_calendar`

Get crop calendar data.

**Response (200):**

```json
{
  "ok": true,
  "calendar": [
    {"crop": "Rice", "kharif": "Jun-Sep", "rabi": "Nov-Feb"},
    {"crop": "Wheat", "kharif": "-", "rabi": "Nov-Apr"},
    {"crop": "Maize", "kharif": "Jun-Sep", "rabi": "Oct-Dec"},
    {"crop": "Banana", "kharif": "Year-round", "rabi": "Year-round"}
  ]
}
```

---

## Sessions

### GET `/api/list_sessions`

List recent advisory sessions.

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | int | 100 | Maximum sessions to return |

**Response (200):**

```json
{
  "ok": true,
  "sessions": [
    {
      "id": "a1b2c3d4e5f6g7h8",
      "created_at": "2025-09-18T06:26:55",
      "question": "banana leaves are drying up",
      "crop": "banana",
      "location": "Pune"
    }
  ]
}
```

### GET `/api/get_session/<session_id>`

Get full session details including message history.

**Response (200):**

```json
{
  "ok": true,
  "session": {
    "session_id": "a1b2c3d4e5f6g7h8",
    "created_at": "...",
    "language": "English",
    "question": "...",
    "answer": "...",
    "messages": [
      {"role": "user", "text": "...", "ts": "..."},
      {"role": "assistant", "text": "...", "ts": "..."}
    ],
    "image_preview": "/static/uploads/...",
    "weather_info": "..."
  }
}
```

---

## WhatsApp

### POST `/api/send_whatsapp`

Send a WhatsApp message via Twilio.

**Request Body:**

```json
{
  "phone": "+917057965991",
  "message": "Weather alert: Temperature 38C in Delhi"
}
```

**Response (200):**

```json
{
  "ok": true,
  "info": {
    "sid": "SMxxxxxxxx",
    "status": "queued"
  }
}
```

---

## WhatsApp Bot (`whatsappbot.py`)

Runs on a separate port (default 5000).

### GET `/webhook`

Meta webhook verification challenge.

**Query Params:** `hub.verify_token`, `hub.challenge`

### POST `/webhook`

Receive WhatsApp messages. Handles:
- **Text messages:** AI-generated response using Gemini with weather context
- **Image/document messages:** Plant image analysis using Gemini Vision
