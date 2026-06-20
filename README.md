# DocumentAI — AI Document Verification System

Full-stack final-year project: **MERN + Python (OCR, Computer Vision, Validation)**.

## Features

- User registration & JWT login
- Upload JPG, PNG, PDF documents
- OCR text extraction (Tesseract)
- Image preprocessing & blur detection (OpenCV)
- Authenticity / forgery heuristics (noise, ELA, resolution)
- Document-type validation (PAN, Aadhaar, marksheet, etc.)
- Verification history & detailed result page
- MongoDB storage for documents and results

## Project Structure

```
documentai/
├── client/          # React (Vite) frontend
├── server/          # Node.js + Express API
├── ai-service/      # Python FastAPI (OCR + CV)
└── docker-compose.yml
```

## Prerequisites

| Tool | Version |
|------|---------|
| Node.js | 18+ |
| Python | 3.10+ |
| MongoDB | 7 (local or Docker) |
| Tesseract OCR | Must be installed on system |

### Install Tesseract

**Windows:** Download installer from [GitHub tesseract](https://github.com/UB-Mannheim/tesseract/wiki), install, then add to PATH:
`C:\Program Files\Tesseract-OCR`

**macOS:** `brew install tesseract`

**Linux:** `sudo apt install tesseract-ocr`

PDF uploads work out of the box (no Poppler needed).

## Quick Start

### 1. Start MongoDB

```bash
docker compose up -d
```

Or use local MongoDB on `mongodb://127.0.0.1:27017/documentai`

### 2. AI Service (Python)

```bash
cd ai-service
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS/Linux
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 3. Backend (Node)

```bash
cd server
copy .env.example .env         # Windows
# cp .env.example .env         # macOS/Linux
npm install
npm run dev
```

### 4. Frontend (React)

```bash
cd client
npm install
npm run dev
```

Open **http://localhost:5173**

### One command (recommended)

From project root — starts **API + React + AI service**:

```bash
npm install
npm run install:all    # first time only (installs Python deps)
npm start
```

## Environment Variables

**server/.env**

```
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/documentai
JWT_SECRET=your_super_secret_jwt_key_here
AI_SERVICE_URL=http://127.0.0.1:8000
CLIENT_URL=http://localhost:5173
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login |
| GET | `/api/health` | System health |
| POST | `/api/documents/upload` | Upload & verify (auth) |
| GET | `/api/documents` | List user documents |
| GET | `/api/documents/:id` | Get result |

**AI service:** `POST http://localhost:8000/verify`

## Testing Tips

1. Use a **clear, high-resolution** scan (not blurry).
2. For PAN test, include text like `ABCDE1234F` in the image.
3. Use **synthetic/sample documents** only — do not commit real Aadhaar/PAN.
4. Dashboard shows AI/Mongo connection status.

## Viva / Report Points

- Architecture: React → Express → FastAPI → Tesseract/OpenCV
- Security: JWT, rate limit, file type validation, masked sensitive fields
- Limitations: Assistive verification only, not legal proof
- Future: CNN forgery model, Redis queue, LayoutLM

## License

Educational use — college project.
