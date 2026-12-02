# Hack-A-Code

A desktop app for learning data structures and algorithms without an internet connection. It has a learning path, a problem list, and a local judge that runs Python solutions against test cases.

Students in places with unreliable internet often can't use online coding platforms. Hack-A-Code puts the lessons and practice problems on the student's own computer, so they can study and check their answers offline. A four-person team built it at a hackathon in April 2023, where it took 3rd place out of 52 teams and won a 400 USD prize. It is a working prototype, not a finished product.

![Hack-A-Code dashboard](docs/screenshots/dashboard.png)

| Problem list, served by the local API | A lesson from the learning path |
|---|---|
| ![Problem list](docs/screenshots/problems.png) | ![Dynamic programming lesson](docs/screenshots/lesson.png) |

## Quick start

You need Node.js 22 or later. The judge also needs Python 3.

Start the API in one terminal. It listens on port 8000 and uses the SQLite database in `backend/data`.

```sh
cd backend
npm ci
cp .env_examples .env
npm start
```

Start the desktop app in a second terminal:

```sh
cd frontend
npm ci
npm start
```

The window opens on the dashboard. The Problems page loads its list from the API, so start the backend first.

## How it works

- `frontend/` is an Electron app. It loads static HTML pages from `frontend/site`, which were designed in WYSIWYG Web Builder 16. The Problems and problem pages call the API at `http://localhost:8000/v1`.
- `backend/` is an Express API with a SQLite database. It stores users, questions and submissions, and issues JWTs at signup.
- `backend/Test-Checker/` is the judge. For question `N`, it runs a Python file from `Test-Checker/N/submissions/`, feeds it `input.in` on stdin, and compares the output with `output.out`.

### API routes

| Method | Route | Login required |
|---|---|---|
| GET | `/v1` (health check) | No |
| GET, POST | `/v1/user` | No |
| GET, PUT, DELETE | `/v1/user/:id` | Yes |
| GET, POST | `/v1/question` | No |
| GET | `/v1/question/filter` | No |
| GET | `/v1/question/:id` | No |
| PUT, DELETE | `/v1/question/:id` | Yes |
| GET, POST | `/v1/submission` | Yes |
| GET | `/v1/submission/filter` | Yes |
| GET, PUT, DELETE | `/v1/submission/:id` | Yes |

`POST /v1/user` takes `username`, `password`, `email` and `full_name`, and returns a token. Send it as `Authorization: Bearer <token>`.

## Project status

This is the code as the team left it after the hackathon. These parts are unfinished:

- 6 of the 36 learning-path lessons have content. The others show a "coming soon" page.
- The database has 4 sample problems, taken from Codeforces. The Problems page header still says 700+.
- Submitting a solution from the app doesn't work. The problem page always requests question 2, which doesn't exist, and it sends no login token.
- The judge has test cases for question 3 only. It runs `python`, so on systems that only have `python3` a submission crashes the API. It also reads the output file before the Python process finishes, so a verdict can belong to the previous submission.
- `GET /v1/user` needs no login and returns password hashes.
- The dashboard user name is hard-coded, and the logo image is missing.
- The app uses Electron 24, which no longer gets security updates.

## Team

Four people built Hack-A-Code. Three of them committed to this repository.

- [Wubshet Zeleke](https://github.com/wubeZ): team captain, backend API and database
- [Amanuel Alemayehu](https://github.com/amanz55): judge
- [matiows](https://github.com/matiows): desktop app and pages

## License

MIT. See [LICENSE](LICENSE).
