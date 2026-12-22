# Real Estate Assistant

An AI-powered assistant for real estate agencies. It will answer client inquiries through a web chat, help them find properties and schedule visits.

> **Status:** early development. The features below are planned and not available yet.

## Planned features

- Web chat that answers client inquiries
- Property search based on each client's needs
- Visit scheduling without overlapping appointments

## Tech stack (planned)

- **Language:** Python
- **API:** FastAPI
- **Database:** PostgreSQL

## Project structure

```text
real-estate-assistant/
├── backend/
│   └── app/
│       ├── api/        # HTTP endpoints
│       ├── models/     # Database models
│       ├── schemas/    # Input and output validation
│       ├── services/   # Business logic
│       └── db/         # Database connection
├── migrations/         # Versioned database changes
├── tests/              # Automated tests
├── docs/               # Diagrams and technical decisions
├── scripts/            # Helper scripts
├── .env.example        # Environment variables template
├── .gitignore
└── README.md
```

## Development workflow

- One branch per task
- Every change reaches `main` through a pull request
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)

## License

This repository is public for viewing purposes only. No open source license is granted. All rights reserved.