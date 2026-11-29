<!-- LIFEGRAPH AI | Project Documentation -->

<div align="center">

# LIFEGRAPH AI

### Connected Intelligence Platform

**Graph Analytics · Vector Search · AI-Powered Insights**

Explore connected data, analyse relationships, and discover meaningful patterns through a unified graph and semantic-search platform.

<p>
  <a href="https://lifegraph-ai-1-o6ek.onrender.com"><strong>Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/meermudasir/LIFEGRAPH-AI"><strong>Source Code</strong></a>
  &nbsp;·&nbsp;
  <a href="https://lifegraph-ai-xdur.onrender.com/docs"><strong>API Documentation</strong></a>
</p>

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-Graph_Analytics-013243?style=flat-square)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active_Development-blue?style=flat-square)

</div>

---

## Overview

**LIFEGRAPH AI** is an application focused on connected intelligence: understanding how entities relate to one another and finding semantically similar information.

The project brings together a browser-based dashboard, a Python API, graph-processing capabilities, vector-based text similarity, data persistence, and user authentication.

It is being developed as a practical exploration of how graph analytics and semantic search can work together in one platform.

## Key capabilities

| Capability | Description |
|---|---|
| **Graph analytics** | Represent and explore entities and their relationships with NetworkX. |
| **Vector search** | Convert text into TF-IDF feature vectors and retrieve similar content. |
| **Intelligence insights** | Provide API workflows for deriving insights from connected data. |
| **REST API** | FastAPI route groups for dashboard, graph, vector, query, intelligence, analytics, and authentication. |
| **User authentication** | Email/password registration and login, signed tokens, and HttpOnly session cookies. |
| **Data persistence** | SQLAlchemy models with SQLite for local development and PostgreSQL support. |
| **Web dashboard** | Browser-based interface built with HTML, CSS, and JavaScript. |

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Graph processing | NetworkX |
| Vector / ML utilities | NumPy, scikit-learn (TF-IDF) |
| Database | SQLAlchemy, SQLite, PostgreSQL driver |
| Authentication | bcrypt, PyJWT, Google OAuth integration |
| Frontend | HTML5, CSS3, JavaScript |
| Testing | pytest |
| Deployment | Render |

## Architecture

```text
                  LIFEGRAPH AI
                       |
          +------------+------------+
          |                         |
     Web Dashboard              FastAPI
   HTML / CSS / JS                 |
          |             +----------+----------+
          +------------>|          |          |
                    Graph API  Vector API  Auth API
                       |          |          |
                   NetworkX   TF-IDF     Session &
                    Engine    Search     User Access
                       |          |          |
                       +----------+----------+
                                  |
                         SQLAlchemy Models
                                  |
                         SQLite / PostgreSQL
```

## Repository structure

```text
LIFEGRAPH-AI/
├── backend/
│   ├── api/             # API route modules
│   ├── core/            # Security, OAuth, graph and vector engines
│   ├── data/            # Sample data
│   ├── services/        # Application services
│   ├── config.py        # Environment-based settings
│   ├── database.py      # Database engine and sessions
│   ├── models.py        # Database models
│   ├── schemas.py       # Request and response schemas
│   └── main.py          # FastAPI application entry point
├── tests/               # API and security tests
├── index.html           # Main dashboard
├── login.html           # Login page
├── signup.html          # Registration page
├── style.css            # UI styles
├── script.js            # Dashboard frontend logic
├── auth.js              # Frontend authentication controller
├── requirements.txt     # Python dependencies
└── .env.example         # Environment template
```

## Run locally

### Prerequisites

- Python 3.10 or newer
- Git

### 1. Clone the repository

```bash
git clone https://github.com/meermudasir/LIFEGRAPH-AI.git
cd LIFEGRAPH-AI
```

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Review the values in `.env` before starting the application. The example configuration is intended for local development. Set a strong, unique `SECRET_KEY` and configure the database and allowed frontend origins for your environment.

Google sign-in requires valid Google OAuth credentials and an authorised redirect URI. Leave those values unset if you are not using Google sign-in.

### 5. Start the backend

```bash
uvicorn backend.main:app --reload
```

The local API will be available at:

- API root: http://127.0.0.1:8000/
- Health check: http://127.0.0.1:8000/health
- Interactive API docs: http://127.0.0.1:8000/docs
- Alternative API docs: http://127.0.0.1:8000/redoc

### 6. Start the frontend

Serve the repository's HTML files using a local static development server, such as the VS Code Live Server extension.

Make sure the frontend API base URL points to the backend origin and that the backend CORS configuration allows the frontend origin.

## Run tests

From the repository root:

```bash
python -m pytest -q
```

## Configuration

Application settings are documented in `.env.example`. Important variables include:

- `DATABASE_URL` — database connection string
- `SECRET_KEY` — signing key for sessions
- `ENVIRONMENT` and `DEBUG` — runtime mode
- `CORS_ORIGINS` — allowed frontend origins
- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` — optional Google OAuth credentials
- `VECTOR_MAX_FEATURES`, `DEFAULT_SIMILARITY_THRESHOLD`, and `DEFAULT_TOP_K` — vector-search settings

For production, configure secrets through the hosting provider, use HTTPS, restrict CORS to trusted origins, and use a persistent database. Do not commit `.env`, credentials, tokens, or real user data.

## Security considerations

- Passwords are stored as hashes rather than plain text.
- Session tokens are signed and delivered using HttpOnly cookies.
- Production configuration validates the session signing secret.
- OAuth, CORS, cookie, database, and HTTPS settings must match the deployed environment.

This project is under active development. The presence of security-related components does not represent a third-party security audit or production certification.

## Contributing

Contributions, suggestions, and issue reports are welcome.

1. Open an issue describing the problem or proposed improvement.
2. Keep credentials and personal data out of commits.
3. Add or update tests when changing application behaviour.
4. Run the test suite before submitting a pull request.

## Maintainer

**Mudasir Reyaz**  
AI & ML Student · Project Developer

- GitHub: [@meermudasir](https://github.com/meermudasir)
- Repository: [LIFEGRAPH-AI](https://github.com/meermudasir/LIFEGRAPH-AI)

---

<div align="center">

**LIFEGRAPH AI**  
*Building connected intelligence through graph analytics and semantic search.*

</div>
