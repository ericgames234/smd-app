# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

ericgames234

## Run it with Docker

1. Run `cp .env.example .env` and choose a password in `.env`.
2. Run `docker compose up --build`.
3. Load the data: `DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import`

Page: http://localhost:8080. API: http://localhost:8000/docs.
