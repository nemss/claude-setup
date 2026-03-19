# Environment Setup

> How to get the project running from scratch.

<!-- CUSTOMIZE: Fill in your project's setup steps -->

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| [e.g., Node.js] | [e.g., >= 20] | [e.g., `nvm install 20`] |
| [e.g., PostgreSQL] | [e.g., >= 15] | [e.g., `brew install postgresql`] |

## Environment Variables

<!-- List ALL required env vars. Keep this in sync with .env.example -->

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `DATABASE_URL` | Yes | Database connection string | `postgresql://localhost:5432/myapp` |
| `API_KEY` | Yes | External API key | `sk-...` |
| `PORT` | No | Server port (default: 3000) | `3000` |

## Setup Steps

```bash
# 1. Clone and install
git clone <repo-url>
cd <project>
npm install  # or pip install, cargo build, etc.

# 2. Environment
cp .env.example .env
# Edit .env with your values

# 3. Database
npm run db:migrate  # or equivalent

# 4. Run
npm run dev
```

## Verify Setup

```bash
# Run tests to verify everything works
npm test

# App should be available at
# http://localhost:3000
```

## Common Setup Issues

| Problem | Solution |
|---------|----------|
| Database connection refused | Ensure PostgreSQL is running: `brew services start postgresql` |
| Missing env var errors | Check all required vars are set in `.env` |
| Port already in use | Change `PORT` in `.env` or kill the process using it |
