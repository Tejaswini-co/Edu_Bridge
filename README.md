# EduBridge — Mentor–Mentee Connector

A web application designed to connect students (mentees) with professors or alumni (mentors) based on academic departments, research interests, and project areas.

## Features

- Mentor and mentee registration and login
- Mentor profile management
- Mentor discovery by department and research field
- Project request and acceptance workflow
- Mentor–mentee communication features
- Meeting scheduling support
- Project progress tracking

## Technology Stack

| Area | Technologies |
| --- | --- |
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript, Jinja2 templates |
| Database | MySQL |
| Authentication support | Session middleware, password hashing |
| Supporting libraries | Pydantic, python-multipart, aiofiles |

## Repository Structure

- `app.py` — FastAPI application and route handlers
- `frontend/templates/` — server-rendered HTML templates
- `frontend/static/` — frontend static assets
- `frontend/images/` — image assets
- `requirements.txt` — pinned Python dependencies
- `uploads/`, `uploaded_photos/` — runtime upload directories

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Tejaswini-co/Edu_Bridge.git
cd Edu_Bridge
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\\Scripts\\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure MySQL and application settings

Create the MySQL database and tables expected by the application, then configure database connection details and a strong session secret for your local environment. Review the application configuration before running it; do not reuse credentials found in source code.

### 5. Start the FastAPI application

```bash
uvicorn app:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). FastAPI's interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Security and Deployment Notes

- This repository should be treated as a development/educational project until its configuration has been reviewed.
- Before any public or production deployment, move database credentials and session secrets out of source code and into environment-based configuration.
- Use a strong, unique session secret; restrict CORS to trusted origins; validate uploaded filenames and file sizes; and protect uploaded files from unintended public access.
- Never commit real credentials, private keys, or production data.

## Author

**G. Tejaswini** — Computer Science and Engineering, NIT Delhi.
GitHub: [@Tejaswini-co](https://github.com/Tejaswini-co)
