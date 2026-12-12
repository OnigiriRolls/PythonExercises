# WeatherApp

## Overview

WeatherApp is a Django web application where registered users can fetch the current weather by city name or coordinates, save readings to their account, and review a filterable history with temperature averages. Weather data comes from the Weatherbit API and is stored in MySQL.

## Features

- User registration, login and logout with Django authentication.
- Current weather lookup by city or by latitude/longitude.
- Weather readings saved per user and location.
- Average temperature calculated from a user's saved readings.
- Paginated weather history with filters by location and temperature.
- AJAX updates without page reloads.

## Technologies

- Python 3.12, Django 6.1.4
- MySQL 8.4 via `mysqlclient`
- Weatherbit Current Weather API
- HTML, CSS, vanilla JavaScript
- Docker / Docker Compose

## Setup & Running

The application requires MySQL. Configure these environment variables (read in `config/settings.py`):

- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_HOST`
- `DB_PORT`
- `WEATHERBIT_API_KEY`
- `WEATHERBIT_API_URL`
- `DB_ROOT_PASSWORD`
- `DJANGO_SECRET_KEY`
- `DJANGO_DEBUG`

### Option 1: Docker Compose

Create `WeatherApp/.env`:

```env
DB_NAME=weather_db
DB_USER=weather_user
DB_PASSWORD=change-me
DB_ROOT_PASSWORD=change-me-too
WEATHERBIT_API_KEY=your-weatherbit-api-key
WEATHERBIT_API_URL=weatherbit-url
DJANGO_SECRET_KEY=your-django-key
```

Then start the stack and apply migrations:

```bash
docker compose up --build
docker compose exec web python manage.py migrate
```

The app runs at <http://localhost:8000>.

### Option 2: Local Python

```bash
python -m venv .venv
# source .venv/bin/activate     # macOS / Linux
.venv\Scripts\activate      # Windows
pip install -r requirements.txt
```

Create a MySQL database matching your configuration, then set the environment variables in your shell. PowerShell example:

```powershell
$env:DB_NAME="weather_db"
$env:DB_USER="weather_user"
$env:DB_PASSWORD="change-me"
$env:DB_HOST="localhost"
$env:DB_PORT="3306"
$env:WEATHERBIT_API_KEY="your-weatherbit-api-key"
```

Apply migrations and start the development server:

```bash
python manage.py migrate
python manage.py runserver
```

For local runs, export the environment variables manually. Docker Compose loads them from .env.

## Running Tests

From the `WeatherApp` folder:

```bash
python manage.py test
```

With Docker Compose:

```bash
docker compose exec web python manage.py test
```

The tests use Django's test runner and need a reachable MySQL database, since Django creates a test database.

## Screenshots

### Login
![Login](docs/screenshots/01-login.png)

### Weather Dashboard
![Weather Dashboard](docs/screenshots/03-dashboard.png)

### Weather History
![Weather History](docs/screenshots/02-history.png)
