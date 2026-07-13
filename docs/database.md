# Data Storage

KrishiConnect uses a **file-based storage model** with no external database. This document describes the storage structure and data formats.

---

## Storage Locations

All runtime data is stored under `website_new/output/`:

```
output/
├── sessions/          # Advisory session JSON files
├── uploads/           # Raw uploaded audio and image files
├── feedback.csv       # Advisory query log
└── chat_history.csv   # Chatbot message log
```

User-uploaded images are also copied to `website_new/static/uploads/` for serving via the web server.

---

## Session Files

**Location:** `output/sessions/<session_id>.json`

Each advisory query creates a session file with a randomly generated 16-character hex ID.

### Schema

```json
{
  "session_id": "a1b2c3d4e5f6g7h8",
  "created_at": "2025-09-18T06:26:55.183015",
  "language": "English",
  "question": "banana leaves are drying up",
  "transcription": null,
  "query_augmented": "banana leaves are drying up",
  "location": "Pune",
  "crop": "banana",
  "weather_info": "Location: Pune | Temp: 32C ...",
  "image_saved": true,
  "image_path": "/path/to/output/uploads/abc_img.jpg",
  "image_preview": "/static/uploads/abc_img.jpg",
  "answer": "AI-generated advisory response...",
  "messages": [
    {
      "role": "user",
      "text": "banana leaves are drying up",
      "ts": "2025-09-18T06:26:55.183015"
    },
    {
      "role": "assistant",
      "text": "AI-generated advisory response...",
      "ts": "2025-09-18T06:26:55.183015"
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `session_id` | string | Unique hex token (16 chars) |
| `created_at` | string | ISO 8601 UTC timestamp |
| `language` | string | `"English"` or `"Hindi"` |
| `question` | string | Original user query text |
| `transcription` | string/null | Whisper transcription if voice was used |
| `query_augmented` | string | Query with transcription appended |
| `location` | string | User-provided location |
| `crop` | string | User-selected crop type |
| `weather_info` | string | Weather data summary |
| `image_saved` | bool | Whether an image was uploaded and saved |
| `image_path` | string | Absolute path to saved image |
| `image_preview` | string | Web-accessible image URL |
| `answer` | string | Full AI response |
| `messages` | array | Conversation history (user + assistant turns) |

---

## Feedback Log

**Location:** `output/feedback.csv`

Logs every advisory query submitted through `/api/get_advice`.

### Columns

| Column | Description |
|---|---|
| `timestamp` | ISO 8601 UTC timestamp |
| `session_id` | Associated session ID |
| `location` | User-provided location |
| `crop` | User-selected crop |
| `query` | Original user query |
| `answer_excerpt` | First 300 characters of the AI response |
| `language` | Language used |

---

## Chat History

**Location:** `output/chat_history.csv`

Logs every chatbot message sent through `/api/chat`.

### Columns

| Column | Description |
|---|---|
| `timestamp` | ISO 8601 UTC timestamp |
| `session_id` | Associated session ID (empty for new chats) |
| `message` | User's chat message |
| `answer` | Full AI response |
| `language` | Language used |

---

## Knowledge Base

**Location:** `website_new/kb/programs/`

Plain text files containing information about Indian government agricultural schemes. Files are loaded at runtime based on the selected language.

### File Naming Convention

- English: `<scheme_name>.txt`
- Hindi: `<scheme_name>.hi.txt`

### Classification

Documents are auto-classified into categories using keyword matching:

| Category | Keywords |
|---|---|
| **Loans** | loan, kcc, credit, interest, finance, kisan |
| **Insurance** | insurance, pmfby, fasal, bima, premium, claim |
| **Mechanization** | mechaniz, smam, machine, tractor, custom hiring, chc |
| **Policies & Subsidies** | policy, subsid, pm-kisan, pmkisan, scheme, support, subvention, grant, subsidy |
| **Other** | (catch-all) |

### Included Schemes

| File | Scheme |
|---|---|
| `pmfby.txt` | Pradhan Mantri Fasal Bima Yojana (Crop Insurance) |
| `kcc.txt` | Kisan Credit Card |
| `pmkisan.txt` | PM-KISAN (Direct Income Support) |
| `smam.txt` | Sub-Mission on Agricultural Mechanization |
| `loans_overview.txt` | Agricultural Loans & Interest Subvention |
| `insurance_overview.txt` | Crop Insurance Overview |
| `mechanization_overview.txt` | Mechanization Field Implementation |
| `policies_subsidies_overview.txt` | Policies & Subsidies Guide |
| `other_programs_overview.txt` | FPO Support, Cold Storage, Training |

---

## Limitations

1. **No concurrent access safety** — File-based storage has no locking mechanism. Concurrent writes may cause data corruption.
2. **No indexing** — Session lookup is O(n) over directory listing.
3. **No cleanup** — Session files and uploads accumulate without automatic deletion.
4. **CSV append-only** — Feedback and chat history CSVs grow indefinitely.
5. **No backup strategy** — Data is stored locally with no replication.

For production use, consider migrating to PostgreSQL, MongoDB, or a managed database service.
