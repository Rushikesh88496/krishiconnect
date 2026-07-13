<div align="center">

# KrishiConnect

### AI-Powered Agricultural Advisory Platform for Indian Farmers

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Gemini AI](https://img.shields.io/badge/Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**KrishiConnect** is a multilingual, AI-driven web platform that empowers Indian farmers with personalized crop advisory, weather-aware recommendations, government scheme discovery, and actionable farming insights — accessible via web and WhatsApp.

---

</div>

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Folder Structure](#folder-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Overview](#api-overview)
- [Authentication](#authentication)
- [User Roles](#user-roles)
- [Screenshots](#screenshots)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Features

### Core Features

- **AI Crop Advisory** — Submit a text question, upload a plant photo, or record voice input to receive AI-powered diagnosis and actionable advice via Google Gemini.
- **Multimodal Input** — Supports text, image (crop/plant photos), and voice (browser-recorded audio with local Whisper transcription) as query inputs.
- **AI Chatbot** — Interactive chatbot that maintains session context for follow-up questions based on prior advisory responses.
- **Government Scheme Discovery** — Browse and query 10+ Indian government agricultural programs (PM-KISAN, PMFBY, KCC, SMAM, etc.) with AI-generated summaries and actionable steps.
- **Crop Calendar** — Seasonal planting and harvesting guide for major Indian crops (Rice, Wheat, Maize, Banana) across Kharif and Rabi seasons.
- **Fertilizer Calculator** — Quick N:P:K (Nitrogen, Phosphorus, Potassium) fertilizer estimates based on crop type and field area with support for Hectares, Acres, and Cents.
- **Weather-Aware Recommendations** — Fetches real-time weather data from OpenWeatherMap and integrates weather context into advisory responses.
- **Bilingual Support** — Full English and Hindi language support across advisory, chatbot, and government scheme content.
- **WhatsApp Integration** — Send weather alerts and advisory summaries directly to farmers via WhatsApp (Twilio) or Meta Cloud API.
- **Admin Dashboard** — Fetch weather alerts, send WhatsApp/SMS notifications, and view feedback/session logs.
- **Session Management** — Advisory sessions are saved as JSON, enabling conversation continuity in the chatbot.
- **Analytics Logging** — Advisory queries, chat history, and feedback are logged to CSV for monitoring and improvement.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.9+, Flask 2.x |
| **LLM / AI** | Google Gemini 2.5 Flash (`google-generativeai`) |
| **Voice Transcription** | OpenAI Whisper (local, no API key needed) + FFmpeg |
| **Weather API** | OpenWeatherMap REST API |
| **WhatsApp (Web)** | Twilio WhatsApp API |
| **WhatsApp (Bot)** | Meta WhatsApp Cloud API (v19.0) |
| **Frontend** | HTML5 (Jinja2 templates), Bootstrap 5.3, Vanilla JavaScript |
| **Styling** | Custom CSS with CSS Variables |
| **Data Storage** | Local JSON (sessions) + CSV (logs) |
| **Deployment** | Vercel (Python serverless) |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Browser (Client)                     │
│  Bootstrap 5.3 + Vanilla JS (no framework required)    │
│  Pages: Home, Advisory, Chatbot, Programs, Calculator, │
│         Crop Calendar, Admin                            │
└──────────────────────┬──────────────────────────────────┘
                       │  REST API (JSON)
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Flask Backend (app.py)                     │
│  ┌─────────────────┐  ┌──────────────────────────────┐  │
│  │  Template Routes │  │     API Endpoints            │  │
│  │  /, /advisory,   │  │  /api/get_advice             │  │
│  │  /chatbot, etc.  │  │  /api/chat                   │  │
│  └─────────────────┘  │  /api/transcribe_local        │  │
│                        │  /api/fetch_weather           │  │
│  ┌─────────────────┐  │  /api/fertilizer_calc         │  │
│  │  Knowledge Base  │  │  /api/programs_query          │  │
│  │  kb/programs/    │  │  /api/list_programs           │  │
│  │  (EN + HI .txt) │  │  /api/send_whatsapp           │  │
│  └─────────────────┘  │  /api/list_sessions           │  │
│                        │  /api/crop_calendar           │  │
│  ┌─────────────────┐  └──────────────────────────────┘  │
│  │  Output Storage  │                                   │
│  │  output/sessions │  ┌──────────────────────────────┐  │
│  │  output/uploads  │  │  External Services           │  │
│  │  output/*.csv    │  │  Google Gemini (LLM)         │  │
│  └─────────────────┘  │  OpenWeatherMap (Weather)     │  │
│                        │  Twilio / Meta (WhatsApp)     │  │
│                        │  Whisper (Local ASR)          │  │
│                        └──────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│          WhatsApp Bot (whatsappbot.py)                   │
│  Standalone Flask app for Meta WhatsApp Cloud API       │
│  Handles: text replies, image-based crop diagnosis      │
│  Uses: LangChain + Gemini 1.5 Flash                     │
└─────────────────────────────────────────────────────────┘
```

**Data Flow:**
1. Farmer submits a query via web UI (text, image, or voice).
2. Flask backend enriches the query with weather data and government scheme context.
3. Enriched prompt is sent to Google Gemini for AI response generation.
4. Response is returned to the frontend and logged to CSV.
5. Session state is saved as JSON for chatbot continuity.

---

## Folder Structure

```
agriai-hackathon-main/
├── .gitignore
├── README.md
├── vercel.json                          # Vercel deployment config
├── whatsappbot.py                       # Standalone WhatsApp bot (Meta Cloud API)
│
└── website_new/                         # Main Flask application
    ├── app.py                           # Flask backend (routes, APIs, LLM, Whisper)
    ├── requirements.txt                 # Python dependencies
    │
    ├── templates/                       # Jinja2 HTML templates
    │   ├── index.html                   # Home page / landing
    │   ├── advisory.html                # Multimodal crop advisory page
    │   ├── chatbot.html                 # AI chatbot with session context
    │   ├── programs.html                # Government scheme browser
    │   ├── crop-calendar.html           # Seasonal crop calendar
    │   ├── fertilizer-calculator.html   # NPK fertilizer calculator
    │   ├── admin.html                   # Admin dashboard (weather + WhatsApp)
    │   ├── login.html                   # Login page (placeholder)
    │   └── signup.html                  # Signup page (placeholder)
    │
    ├── static/
    │   ├── css/
    │   │   └── styles.css               # Custom CSS (green theme)
    │   └── uploads/                     # User-uploaded images (served statically)
    │
    ├── kb/                              # Knowledge base
    │   └── programs/                    # Government scheme documents
    │       ├── pmfby.txt                # PMFBY crop insurance (EN)
    │       ├── pmfby.hi.txt             # PMFBY (Hindi)
    │       ├── kcc.txt                  # Kisan Credit Card (EN)
    │       ├── kcc.hi.txt               # KCC (Hindi)
    │       ├── pmkisan.txt              # PM-KISAN (EN)
    │       ├── pmkisan.hi.txt           # PM-KISAN (Hindi)
    │       ├── smam.txt                 # SMAM mechanization (EN)
    │       ├── smam.hi.txt              # SMAM (Hindi)
    │       ├── loans_overview.txt       # Agricultural loans (EN)
    │       ├── insurance_overview.txt   # Crop insurance overview (EN)
    │       ├── mechanization_overview.txt  # Mechanization tips (EN)
    │       ├── policies_subsidies_overview.txt  # Policies & subsidies (EN)
    │       ├── policies.hi.txt          # Policies (Hindi)
    │       ├── subsidies.hi.txt         # Subsidies (Hindi)
    │       └── other_programs_overview.txt  # Other programs (EN)
    │
    └── output/                          # Runtime data (auto-created)
        ├── sessions/                    # Advisory session JSON files
        ├── uploads/                     # Raw uploaded audio/images
        ├── feedback.csv                 # Advisory feedback log
        └── chat_history.csv            # Chatbot conversation log
```

---

## Getting Started

### Prerequisites

- **Python** 3.9+ (recommended 3.10 or 3.11)
- **pip** installed and on PATH
- **FFmpeg** (required for Whisper voice transcription)
  - Windows: Download from https://ffmpeg.org and add to PATH
  - macOS: `brew install ffmpeg`
  - Linux: `sudo apt install ffmpeg`

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/yourusername/agriai-hackathon.git
cd agriai-hackathon
```

**2. Create and activate a virtual environment**

```bash
cd website_new

# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate

# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> If PowerShell blocks scripts, run as Admin: `Set-ExecutionPolicy RemoteSigned`

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. (Optional) Install Whisper for voice transcription**

```bash
pip install openai-whisper
```

> Whisper requires FFmpeg installed on the system. First run will download the model (~1GB for `small`).

**5. Set environment variables**

```bash
# Linux / macOS
export GEMINI_API_KEY="your-gemini-api-key"
export OPENWEATHER_API_KEY="your-openweather-key"

# Windows (PowerShell)
$env:GEMINI_API_KEY = "your-gemini-api-key"
$env:OPENWEATHER_API_KEY = "your-openweather-key"
```

**6. Start the application**

```bash
python app.py
```

The app will start at `http://localhost:8501`.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | **Yes** | Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) |
| `OPENWEATHER_API_KEY` | Optional | OpenWeatherMap API key for weather-aware advisory |
| `TWILIO_SID` | Optional | Twilio Account SID for WhatsApp messaging |
| `TWILIO_TOKEN` | Optional | Twilio Auth Token |
| `TWILIO_FROM` | Optional | Twilio WhatsApp number (format: `whatsapp:+1415xxxxxxx`) |
| `PORT` | Optional | Server port (default: `8501`) |

**For WhatsApp Bot (`whatsappbot.py`):**

| Variable | Required | Description |
|---|---|---|
| `GOOGLE_API_KEY` | **Yes** | Google API key for Gemini |
| `OPENWEATHER_API_KEY` | Optional | OpenWeatherMap API key |
| `WHATSAPP_TOKEN` | **Yes** | Meta WhatsApp Cloud API bearer token |
| `PHONE_NUMBER_ID` | **Yes** | Meta WhatsApp Phone Number ID |
| `VERIFY_TOKEN` | **Yes** | Custom token for webhook verification |
| `PORT` | Optional | Server port (default: `5000`) |

---

## API Overview

### Template Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Home page with feature overview |
| GET | `/advisory` | Multimodal crop advisory form |
| GET | `/chatbot` | AI chatbot with session context |
| GET | `/programs` | Government scheme browser |
| GET | `/crop-calendar` | Seasonal crop calendar |
| GET | `/fertilizer-calculator` | NPK fertilizer calculator |
| GET | `/admin` | Admin dashboard (weather + alerts) |

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/get_advice` | Submit advisory query (text/image/voice). Returns AI answer + session ID. |
| POST | `/api/chat` | Send chatbot message with optional session context. |
| POST | `/api/transcribe_local` | Transcribe audio file using local Whisper. |
| POST | `/api/fetch_weather` | Fetch and interpret weather data for a location. |
| POST | `/api/send_whatsapp` | Send WhatsApp message via Twilio. |
| POST | `/api/fertilizer_calc` | Calculate NPK fertilizer requirements. |
| POST | `/api/programs_query` | AI Q&A on selected government scheme documents. |
| POST | `/api/list_programs` | List programs by category and language. |
| GET | `/api/list_categories` | List available program categories. |
| GET | `/api/crop_calendar` | Get crop calendar data. |
| GET | `/api/list_sessions` | List recent advisory sessions. |
| GET | `/api/get_session/<id>` | Get full session details by ID. |
| GET | `/health` | Health check endpoint. |
| GET | `/_pages` | Diagnostic: list routes and templates. |

### WhatsApp Bot Routes (`whatsappbot.py`)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/webhook` | Meta webhook verification |
| POST | `/webhook` | Receive and respond to WhatsApp messages |

---

## Authentication

The current version operates **without authentication** — all features are publicly accessible. The `login.html` and `signup.html` templates exist as placeholders (commented out) for a future user authentication system.

A session-based identity approach is used internally where advisory sessions are tracked by generated `session_id` values (random hex tokens) stored in JSON files.

---

## User Roles

| Role | Access | Description |
|---|---|---|
| **Farmer (Public)** | All pages | Can use advisory, chatbot, programs, calculator, and calendar |
| **Admin** | All pages + Admin dashboard | Can fetch weather alerts, send WhatsApp/SMS notifications, and view logs |

> No role-based access control is currently enforced. The `/admin` page is accessible to all users.

---

## Screenshots

### Home Page
<!-- Add screenshot here -->
```
[Landing page with feature cards and hero banner]
```

### Advisory Page
<!-- Add screenshot here -->
```
[Multimodal advisory form with text, image upload, and voice recording]
```

### Chatbot
<!-- Add screenshot here -->
```
[Chat interface with session selector and message history]
```

### Government Programs
<!-- Add screenshot here -->
```
[Category-filtered program browser with AI query integration]
```

### Fertilizer Calculator
<!-- Add screenshot here -->
```
[NPK calculator with crop and area inputs]
```

### Admin Dashboard
<!-- Add screenshot here -->
```
[Weather fetch, WhatsApp sender, and alert management]
```

---

## Future Improvements

- **User Authentication** — Implement secure login/signup with role-based access control (farmer, admin, Krishi Officer).
- **Database Migration** — Replace CSV/JSON file storage with PostgreSQL or MongoDB for scalability.
- **Advanced RAG Pipeline** — Implement vector-based retrieval using FAISS/sentence-transformers for more accurate knowledge base queries.
- **Mobile App** — Build a React Native or Flutter mobile app for offline-first farmer experience.
- **SMS Integration** — Enable advisory delivery via SMS for areas with limited internet.
- **Multi-Crop Knowledge Base** — Expand crop-specific disease/pest databases beyond current coverage.
- **Offline Voice Processing** — Optimize Whisper for edge deployment on low-bandwidth devices.
- **Analytics Dashboard** — Visualize usage patterns, popular queries, and regional trends.
- **Krishi Officer Portal** — Enable agricultural officers to manage advisory queues and escalate complex cases.
- **Crop Price Integration** — Add real-time mandi (market) price data for informed selling decisions.
- **Irrigation Scheduling** — Weather + soil-based irrigation recommendations.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Author

**Built for the AgriAI Hackathon**

- Contributors: Varad Deshpande, Rushikesh, and team
- GitHub: [@yourusername](https://github.com/yourusername)
