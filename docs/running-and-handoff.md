# Running and handing over

## Where it runs

The backend and the website widget are two separate services on Google Cloud Run, each packaged with Docker. The database, sign-in, and notifications are on Firebase. All of it belongs to URC's own project.

## Updating it

| What changes | What it takes |
| --- | --- |
| A bill, a picture, or its districts | Staff edit the database. Live right away |
| A video | Staff edit the YouTube playlist |
| The backend | One command builds and releases a new version |
| The widget | The same, as its own service |
| The app | A new build |

If a backend release goes wrong, traffic can be switched back to an earlier version.

## Handing it over

URC needs to be able to run this without me. The private repo includes:

- **A setup guide** for a new developer, from installing the tools to running the app on a phone
- **A handoff guide** covering the accounts, database, backend, app, deployment, and troubleshooting
- **An illustrated guide for staff** on [building a bill page](features/building-a-bill-page.md) and choosing its districts
- **A list of known issues**, each with where it is and what to do about it

The project lives on URC's GitHub account, so it stays with them whoever works on it next.
