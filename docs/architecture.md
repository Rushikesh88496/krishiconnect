# Architecture

This document describes the high-level architecture of KrishiConnect.

## Overview

KrishiConnect is a monolithic Flask web application with a separate standalone WhatsApp bot. The main application serves both HTML pages (via Jinja2 templates) and a JSON REST API consumed by frontend JavaScript.

## Components

### 1. Flask Web Application (`website_new/app.py`)

The central component handling all web routes and API endpoints.

**Responsibilities:**
- Serve HTML pages via Jinja2 template rendering
- Process advisory queries (text, image, voice)
- Manage advisory sessions (create, store, retrieve)
- Integrate with Google Gemini for AI response generation
- Fetch weather data from OpenWeatherMap
- Transcribe audio using local Whisper model
- Send WhatsApp messages via Twilio
- Load and query government scheme knowledge base documents
- Log feedback and chat history to CSV files

### 2. WhatsApp Bot (`whatsappbot.py`)

A standalone Flask application that connects to the Meta WhatsApp Cloud API.

**Responsibilities:**
- Receive incoming WhatsApp messages via webhook
- Process text messages with contextual AI responses
- Analyze plant images sent via WhatsApp for disease detection
- Fetch weather data on-demand based on user queries
- Send replies back through WhatsApp Cloud API

**Key difference from main app:** Uses LangChain with Gemini 1.5 Flash for LLM integration, while the main app uses the `google-generativeai` SDK directly with Gemini 2.5 Flash.

### 3. Knowledge Base (`kb/programs/`)

A collection of plain-text documents containing information about Indian government agricultural schemes. Files are organized by language:
- `*.txt` — English
- `*.hi.txt` — Hindi

The backend classifies documents into categories (Loans, Insurance, Mechanization, Policies & Subsidies, Other) using keyword matching and serves them as context for AI queries.

### 4. Frontend (Templates + CSS + JavaScript)

Server-rendered HTML templates with Bootstrap 5.3 for layout and custom CSS for theming. All interactivity is handled by vanilla JavaScript making `fetch()` calls to the backend API.

**No build step required** — no npm, no bundler, no frontend framework.

## Data Flow

### Advisory Request Flow

```
User (Browser)
  │
  ├─ Text input ──────────────────────┐
  ├─ Image upload (base64) ───────────┤
  └─ Voice recording (MediaRecorder) ─┘
                                       │
                                       ▼
                              POST /api/get_advice
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    ▼                  ▼                  ▼
              Transcribe          Fetch Weather     Load KB Docs
              (Whisper)           (OpenWeather)     (kb/programs/)
                    │                  │                  │
                    └──────────────────┼──────────────────┘
                                       │
                                       ▼
                              Build Enriched Prompt
                              (System + Sources + Image + Query)
                                       │
                                       ▼
                              Google Gemini API
                              (gemini-2.5-flash)
                                       │
                                       ▼
                              Response + Save Session
                              + Log to feedback.csv
                                       │
                                       ▼
                              JSON Response to Browser
```

### WhatsApp Bot Flow

```
User (WhatsApp)
  │
  ▼
Meta Cloud API ──webhook──▶ whatsappbot.py
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
               Text Message  Image Message  Weather Query
                    │             │             │
                    ▼             ▼             ▼
              Gemini LLM    Gemini Vision  OpenWeather
                    │             │             │
                    └─────────────┼─────────────┘
                                  │
                                  ▼
                    send_whatsapp_message()
                    (Meta Cloud API)
                                  │
                                  ▼
                          User (WhatsApp)
```

## Storage Model

KrishiConnect uses a file-based storage model:

| Data | Format | Location |
|---|---|---|
| Advisory sessions | JSON | `output/sessions/<session_id>.json` |
| User uploads (images, audio) | Raw files | `output/uploads/` |
| User uploads (served) | Raw files | `static/uploads/` |
| Feedback log | CSV | `output/feedback.csv` |
| Chat history | CSV | `output/chat_history.csv` |
| Knowledge base | Plain text | `kb/programs/*.txt` |

## Key Design Decisions

1. **No database** — File-based storage chosen for hackathon simplicity. Suitable for prototyping but not production.
2. **Local Whisper** — Uses open-source Whisper instead of OpenAI API to avoid API costs and enable offline capability.
3. **Graceful degradation** — All external services (Gemini, OpenWeather, Twilio, Whisper) are optional. The app functions with fallback messages when services are unavailable.
4. **Session as JSON** — Each advisory query creates a session JSON file, enabling the chatbot to reference prior context.
5. **Knowledge base as text files** — Simple to edit, version-control, and extend without database migrations.
