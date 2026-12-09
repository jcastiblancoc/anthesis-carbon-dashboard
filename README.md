# Carbon Emissions Dashboard

A full-stack application for tracking and visualizing carbon-emissions data across countries, activities and emission categories.

## Architecture

The repository contains two application layers:

- **Backend:** Python, Django and Django REST Framework, with PostgreSQL support.
- **Frontend:** Angular 20, TypeScript, Angular Material and Chart.js.
- **Local development:** Docker and Docker Compose configuration.

## Features

- Dashboard-oriented views for emissions data.
- Filtering by country, activity, emission type and time range.
- Backend API separated from the frontend application.
- Automated backend and frontend test commands.

## Repository layout

```text
.
├── backend_anthesis/     # Django API
├── frontend_anthesis/    # Angular application
├── docker-compose.yml
├── INSTALLATION.md
└── README.md
```

## Requirements

- Python 3.12+
- Node.js compatible with the Angular CLI version in package.json
- npm
- PostgreSQL (or the configured Docker service)
- Docker Compose (optional)

## Local setup

### Backend

```bash
cd backend_anthesis
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Configure the backend environment using the repository's environment template and provide local database settings. Keep the real `.env` file out of version control.

### Frontend

```bash
cd frontend_anthesis
npm install
npm start
```

Use the Angular CLI development URL printed in the terminal to open the application.

### Docker

From the repository root, review the environment values required by `docker-compose.yml`, then start the configured services:

```bash
docker compose up --build
```

See [INSTALLATION.md](./INSTALLATION.md) for repository-specific setup details.

## Tests

Backend:

```bash
cd backend_anthesis
pytest
```

Frontend:

```bash
cd frontend_anthesis
npm test
```

## Security

Do not commit `.env` files, database passwords, Django secret keys or other credentials. Use environment variables or a secrets manager for local and deployed environments.

## Author

Jeisson Castiblanco
