# MyDiary API v1

[![Build Status](https://travis-ci.org/mutaimwiti/mydiary-v1.svg?branch=development)](https://travis-ci.org/mutaimwiti/mydiary-v1)
[![Coverage Status](https://coveralls.io/repos/github/mutaimwiti/mydiary-v1/badge.svg?branch=development)](https://coveralls.io/github/mutaimwiti/mydiary-v1?branch=development)

## Overview
MyDiary API v1 is a RESTful backend built with the Flask framework, designed to power diary front-end applications by providing robust user and diary entry management. It features secure JWT authentication and PostgreSQL integration, with a carefully designed custom validation and database abstraction layer.

- **Live URL**: [https://mdiary-v1.herokuapp.com/](https://mdiary-v1.herokuapp.com/)

## Key Features
- User registration & authentication (JWT-based)
- Secure diary entry creation, retrieval, update, and deletion
- PostgreSQL database support
- Custom validation layer with detailed error reporting
- Modular codebase (routes, controllers, models, handlers)
- Comprehensive test suite

## Project Structure
- `app/` — Source code (routes, controllers, models, handlers, etc.)
- `schema/` — SQL migration files
- `tests/` — Organized by feature (unit & integration tests)
- `.env.example` — Environment variable example
- `requirements.txt` — Python dependencies spec
- Additional docs in the `docs/` folder

## Installation

### Requirements
- Python 3.x
- pip
- PostgreSQL

### Steps
1. **Clone the repository**
    ```bash
    git clone https://github.com/mutaimwiti/mydiary-v1.git
    cd mydiary-v1
    ```
2. **Create and adjust an environment file**
    ```bash
    cp .env.example .env
    # Then edit .env for your setup
    ```
3. **Set up a virtual environment**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
4. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

## Environment Variables
The application relies on the following environment variables, typically set in your `.env` file:

- `SESSION_LIFETIME` — Minutes a JWT session/token stays valid
- `APP_KEY` — Secret value used to sign JWT tokens
- **Production Database:**
  - `DB_HOST` — Database server host
  - `DB_USER` — Database username
  - `DB_NAME` — Database name
  - `DB_PASSWORD` — Database password
- **Testing Database:**
  - `TEST_DB_HOST` — Test DB server host
  - `TEST_DB_USER` — Test DB username
  - `TEST_DB_NAME` — Test DB name
  - `TEST_DB_PASSWORD` — Test DB password

See `.env.example` for a template and further details.

## Database Migration / Setup
- See [docs/DB_MIGRATION.md](docs/DB_MIGRATION.md) for SQL schema setup and migration instructions.

## Usage
### Running the App
1. Create your **production database** (see DB_MIGRATION.md for details).
2. Import schema:
    ```bash
    psql -d <your_database_name> -a -f schema/create.sql -U <postgres_user>
    ```
3. Start the Flask app:
    ```bash
    flask run
    ```
### Running Tests
1. Create your **test database** as above.
2. Run the test suite:
    ```bash
    pytest
    ```

## API Documentation
Full reference documentation for all endpoints is provided in [docs/API.md](docs/API.md).

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License
See [LICENSE](LICENSE) for license details (MIT).

## Changelog
Project history and notable changes are tracked in [CHANGELOG.md](CHANGELOG.md).

