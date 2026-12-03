# Setup Instructions

## Prerequisites

- Node.js 20 or later and npm
- Python 3.12 (or 3.10+) and pip
- A free Groq API key, for the AI features: https://console.groq.com/keys

## 1. Clone the repository

```bash
git clone https://github.com/taramard/CareerConnect.git
cd CareerConnect
```

## 2. Install the backend

```bash
cd server
npm install
```

## 3. Set up the AI service (first time only)

1. Create `server/resume-api/.env` containing:
   ```
   GROQ_API_KEY=your_key_here
   ```
   Never commit this file or share your key.
2. Install the Python packages:
   ```bash
   cd server/resume-api
   pip install -r requirements.txt
   ```

## 4. Run the application

The project runs in **three terminals**.

| Terminal | Folder | Command | Port |
|---|---|---|---|
| 1 – main site | `server` | `npm start` | 3000 |
| 2 – resume server | `server` | `npm run start:resume` | 3001 |
| 3 – AI service | `server/resume-api` | `python app.py` | 5001 |

Then open http://localhost:3000.

## 5. Run the tests and static analysis

From the `server` folder:

```bash
npm test       # all unit and acceptance tests (server/tests/*.test.js)
npm run lint   # ESLint over the whole project
```

## Troubleshooting

- **AI feedback shows an error message:** check that terminal 3 is running and that `.env` contains a valid key.
- **Port already in use:** stop the other process, or set `PORT` for the AI service (`PORT=5002 python app.py`).
- **Resume upload is refused:** only PDF and DOCX files up to 5 MB are accepted.
