# API reference

The Flask application is created in `backend/api/__init__.py`. Start it with `python run_server.py`; the default port is `5000`. The dashboard is served at `/` and `/dashboard`. Requests under `/api/*` have CORS enabled by the application factory.

## Health and information

| Method | Path | Description |
|---|---|---|
| GET | `/` | Basic API status response |
| GET | `/health` | Lightweight liveness response |
| GET | `/status` | System and module status |
| GET | `/api/info` | Version and endpoint summary |

## Chat

| Method | Path | Description |
|---|---|---|
| POST | `/api/chat` | Submit a chat message |
| GET | `/api/chat/history` | Retrieve chat history |
| POST | `/api/chat/new` | Start a new conversation |

## Vision

| Method | Path | Description |
|---|---|---|
| POST | `/api/vision/detect` | Submit an image frame for detection |
| GET | `/api/vision/latest` | Retrieve latest frame / detection state |
| GET | `/api/vision/status` | Vision module status |

## Face processing

| Method | Path | Description |
|---|---|---|
| POST | `/api/face/analyze` | Analyze a submitted face image |
| GET | `/api/face/status` | Face module status |
| POST | `/api/face/enroll` | Enroll a face image |
| GET | `/api/face/enrolled` | List enrolled identities |

## Memory

| Method | Path | Description |
|---|---|---|
| GET | `/api/memory` | List stored memories |
| POST | `/api/memory` | Create a memory |
| DELETE | `/api/memory/<memory_id>` | Delete a memory |
| GET | `/api/memory/search` | Search memories |
| POST | `/api/memory/clear` | Clear memory records |
| GET | `/api/memory/conversations` | List stored conversations |

## Voice and display

| Method | Path | Description |
|---|---|---|
| POST | `/api/voice/speak` | Generate / play speech through the configured voice service |
| POST | `/api/voice/transcribe` | Transcribe submitted audio |
| GET | `/api/voice/status` | Voice module status |
| GET | `/api/oled/preview` | OLED preview for the dashboard |
| GET | `/api/oled/status` | Display status |
| POST | `/api/oled/emotion` | Set display emotion / state |

## Request and response formats

The endpoint implementations define the supported JSON keys, multipart fields and response shapes. Consult the corresponding file under `backend/api/routes/` before building a client integration. The API is versioned in the source rather than through a URL prefix. The current app limits incoming request size to 16 MB.
