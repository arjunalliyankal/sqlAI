# AI-Powered SQL Query Generator — Complete Build Guide
> A production-grade AI-native database management platform that converts plain English into executable MySQL queries.


## 1. Project Overview

This application is an **AI-powered database control center** where users can:

- Explore databases visually via an interactive schema graph
- Generate MySQL queries from plain English using Groq (Llama 3.3 70B)
- Review, edit, and approve queries before execution
- Execute queries safely on a live MySQL database
- Monitor real-time activity via WebSockets

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JS |
| Backend | FastAPI (Python) |
| Database | MySQL + SQLAlchemy |
| AI | Groq API (Llama 3.3 70B) |
| Real-Time | WebSockets |
| Schema Viz | D3.js / Cytoscape.js |
| SQL Editor | Monaco Editor |
| Table Rendering | DataTables.js |
| Containerization | Docker + Docker Compose |

## Quick Start
### 1. Clone and configure
git clone <repo>
create .env
# Edit .env with your OpenAI key and MySQL credentials

pip install -r requirements.txt

# Start backend
cd backend
uvicorn main:app --reload

# Serve frontend (separate terminal)
cd frontend
python -m http.server 3000
Open http://localhost:8000

## Usage

1. The left panel shows your live database schema graph
2. Type a natural language query in the center panel
3. Click **Generate SQL** (or Cmd+Enter)
4. Review the AI-generated SQL and explanation
5. Click **Approve & Execute** to run it
6. View results in the right panel

## Safety

- SQL is **never** auto-executed
- High-risk operations (DROP, TRUNCATE, DELETE without WHERE) require double confirmation
- SQL injection detection is built in

## Architecture

- **Backend**: FastAPI + SQLAlchemy + WebSockets
- **AI**: Groq API (Llama 3.3 70B) with schema-aware prompting
- **Frontend**: Vanilla JS with Monaco Editor + D3.js
- **DB**: MySQL 8.0
