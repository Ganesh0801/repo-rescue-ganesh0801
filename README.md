# project

my project

run it with python app.py
@'
# Campus Notice Board

A small API that shows campus club notices in one place, for students.
See the [PRD](docs/PRD.md).

## Tech stack
Node.js (built-in http module and test runner). No external packages.

## Setup
Requires Node.js 18 or later.

```bash
git clone https://github.com/Ganesh0801/repo-rescue-ganesh0801.git
cd repo-rescue-ganesh0801
```

## Run
```bash
npm start
```
Open http://localhost:3000/health or http://localhost:3000/notices

## Test
```bash
npm test
```

## Environment variables
`.env.example` lists the settings. The app does not load `.env` automatically.

| Name | Purpose |
|---|---|
| PORT | Server port (default 3000) |
| ADMIN_API_KEY | Not used by the current code |
| DB_PASSWORD | Not used by the current code |

## Architecture
`src/server.js` serves `/health` and `/notices` from an in-memory list.
Tests are in `tests/` and documents in `docs/`.
'@ | Set-Content -Encoding ascii README.md
git add README.md
git commit -m "docs: add setup, run and test steps to README"