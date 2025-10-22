## Human-in-the-Loop AI Supervisor System (Local)

A small, locally running system that simulates an AI receptionist with escalation to a human supervisor via a simple dashboard.

### Tech Stack
- Backend: FastAPI (Python)
- Voice: Browser Web Speech API (Chrome/Edge)
- Frontend: HTML (Jinja2 templates)
- Database: SQLite (file-based)
- Logging: Python logging

### Features
- Simulated AI call endpoint receives a question and customer id
- Checks a small knowledge base (JSON)
- Greeting/closing intents handled without escalation (e.g., "hello" → spoken greeting)
- Unknown questions create a PENDING help request and log a supervisor notification
- Supervisor dashboard to view and answer requests
- On answer: marks RESOLVED, AI follow-up is logged, KB is updated
- Learned Answers section displays the current KB entries
- Auto-timeout marks UNRESOLVED after 5 minutes if unanswered

### Requirements
- Python 3.10+

### Install
```bash
pip install -r requirements.txt
```

### Run
```bash
uvicorn app.main:app --reload
```
Open `http://localhost:8000/` for the supervisor dashboard.

### Voice demo (browser mic)
1. Open the dashboard in Chrome/Edge.
2. Click "Start Voice" and speak your question. The recognized text is sent to `/calls/simulate`.
3. If known, the AI speaks the answer. If unknown, it speaks the escalation line and a PENDING help request appears in the table.
4. Enter an answer in the row and submit. After redirect, the follow-up is auto-spoken and added to the knowledge base.
5. The "Learned Answers" section at the bottom shows the current knowledge base entries.

Notes:
- The "Actions" column only shows a form for PENDING requests. RESOLVED/UNRESOLVED rows are read-only by design.
- Use Chrome or Edge for voice recognition support.

### Simulate a call
```bash
curl -X POST http://localhost:8000/calls/simulate \
  -H "Content-Type: application/json" \
  -d '{"customer_id": "cust-001", "question": "What are your working hours?"}'
```

### Structure
```
app/
  main.py
  db.py
  models.py
  schemas.py
  kb.py
  routers/
    help_requests.py
  services/
    livekit_sim.py
  templates/
    dashboard.html
initial_data/
  knowledge_base.json
```

### Notes
- LiveKit is simulated to keep everything local; swap in real SDK later if needed.

