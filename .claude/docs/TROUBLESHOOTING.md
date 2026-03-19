# Troubleshooting Guide

> Common problems and their solutions. Updated as issues are discovered.

<!-- This is a living document. Add entries as you encounter and solve problems. -->

## How to Use This Guide

1. Search for your error message or symptom below
2. Follow the solution steps
3. If your issue isn't listed, use `/debug <issue>` to investigate
4. After solving a new issue, add it here via `/docs-update`

## Build / Compilation Issues

<!-- CUSTOMIZE: Add project-specific build issues -->

| Symptom | Cause | Solution |
|---------|-------|----------|
| [error message] | [root cause] | [fix] |

## Runtime Errors

<!-- CUSTOMIZE: Add common runtime errors -->

| Symptom | Cause | Solution |
|---------|-------|----------|
| [error message] | [root cause] | [fix] |

## Database Issues

<!-- CUSTOMIZE: Add database-related issues -->

| Symptom | Cause | Solution |
|---------|-------|----------|
| Migration fails | Pending migrations conflict | `npm run db:migrate:reset` (dev only) |
| Connection timeout | DB not running or wrong URL | Check `DATABASE_URL` and DB service status |

## API / Network Issues

<!-- CUSTOMIZE: Add API-related issues -->

| Symptom | Cause | Solution |
|---------|-------|----------|
| 401 on all requests | Expired or missing auth token | Check token in request headers |
| CORS errors | Missing CORS config | Verify allowed origins in server config |

## Environment Issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| "Missing env var" on startup | `.env` not configured | Copy `.env.example` to `.env` and fill values |
| Wrong Node/Python version | Version mismatch | Use version manager (nvm, pyenv) |
