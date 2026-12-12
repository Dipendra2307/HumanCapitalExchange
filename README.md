# Human Capital Exchange

A skills intelligence platform for internal talent discovery and project staffing — built for **Track 2: Human Capital Exchange** hackathon.

## Demo Scenario: Nimbus Retail

Nimbus Retail (60 employees) wins a project to build a Demand Forecasting Dashboard. The platform identifies internal employees with relevant hidden skills, including time-series forecasting and retail domain knowledge.

## Quick Start

### Docker (recommended)
```bash
docker-compose up --build
```
- Frontend: http://localhost:5173
- Backend API: http://localhost:8000
- API docs: http://localhost:8000/docs

### Manual setup

Backend:
```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python seed_data.py
uvicorn main:app --reload --port 8000
```

Frontend (in a separate terminal):
```bash
cd frontend
npm install
npm run dev
```

## Core Features

- Employee skill profiles with proficiency levels and evidence sources
- Skill extraction and normalization from unstructured text
- Natural-language project intake and required-skill identification
- Ranked internal talent matching with evidence and skill gaps
- Organization-wide gap analysis with train, move, or hire recommendations

## Architecture

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Recharts
- **Backend:** FastAPI, SQLAlchemy, Pydantic
- **Database:** SQLite for development; PostgreSQL-ready design
- **NLP:** spaCy and RapidFuzz for skill extraction and normalization

## Privacy and Ethics

- Evidence is required for every skill
- Protected attributes are excluded from matching
- Recommendations support human decisions; they do not make assignments
- Employees can view and correct their profiles
- No private-message or activity monitoring

## Project Structure

```text
HumanCapitalExchange/
├── .github/workflows/ci.yml
├── backend/
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   ├── seed_data.py
│   ├── skill_service.py
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── lib/
│   │   └── pages/
│   ├── package.json
│   └── vite.config.ts
├── docker-compose.yml
└── README.md
```

## Demo Walkthrough

1. Open the Dashboard and review the organization overview.
2. Open Project Intake and load the demo scenario.
3. Extract and review the required skills.
4. Create the project and view Talent Match results.
5. Explore hidden talent and candidate evidence.
6. Review remaining gaps and recommendations in Gap Analysis.
7. Browse employee profiles and skill information.

## Tests

Backend tests are in `test_backend.py`. Install backend dependencies and run:
```bash
pytest -q
```

## License

MIT — intended for hackathon demonstration.
