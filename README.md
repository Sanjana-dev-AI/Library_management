# Library Management System

A lightweight library administration app built with **Node.js**, **Express**, and **EJS**. It provides a browser-based dashboard for managing students, library cards, book issues/returns, and activity logs. Data is stored locally in JSON files, so no database setup is required.

## Features

- Add, view, edit, and delete student records
- Search students by name, ID, roll number, course, or a field-specific query such as `name:anu`
- Issue, renew, and cancel library cards
- Issue and return books from a student's profile
- Track issued books, issue dates, return dates, fees, and membership details
- View activity logs for a student or search all recorded activity
- Responsive EJS pages with separate CSS for each screen
- Local JSON persistence through `fs-extra`

## Tech Stack

- Node.js
- Express.js
- EJS templates
- HTML, CSS, and browser-side JavaScript
- `body-parser`
- `fs-extra`

## Getting Started

### Prerequisites

- Node.js
- npm

### Install

```bash
npm install
```

### Run the application

```bash
npm start
```

The server listens on `http://localhost:8080` by default. Set a different port with the `PORT` environment variable:

```bash
PORT=3000 npm start
```

On Windows PowerShell:

```powershell
$env:PORT = "3000"; npm start
```

### Development mode

The project includes a Nodemon script:

```bash
npm run dev
```

## Usage

1. Open `http://localhost:8080`.
2. Enter any username and password on the login page; the demo login does not validate credentials.
3. Browse the student list or use the search box.
4. Add a student and open their profile to edit details, manage their library card, or issue a book.
5. Use the return page to select an issued book and record its return.
6. Open `/log` to search activity records.

Search examples:

```text
anu
name:anu
course:B.Tech
roll_no:CS2025
```

## Main Routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/` | Login page |
| `GET` | `/students` | Student list and search |
| `GET` | `/students/add` | Add-student form |
| `POST` | `/students/add` | Create a student |
| `GET` | `/students/view/:id` | Student profile |
| `GET` | `/students/edit/:id` | Edit-student form |
| `POST` | `/students/edit/:id` | Update a student |
| `POST` | `/students/delete/:id` | Delete a student |
| `POST` | `/students/:id/issue` | Issue a book |
| `GET` | `/students/:id/return` | Return-book page |
| `POST` | `/students/:id/return` | Record a book return |
| `POST` | `/students/:id/card` | Issue, renew, or cancel a card |
| `GET` | `/students/:id/log` | Logs for one student |
| `GET` | `/log` | Search all activity logs |

## Project Structure

```text
.
├── index.js                # Express app, routes, and JSON persistence
├── server.js               # Application entry point
├── package.json            # Dependencies and npm scripts
├── data.json               # Student records
├── log.json                # Activity logs
├── views/                  # EJS templates
├── public/                 # CSS and browser-side JavaScript
├── docs/screenshots/       # Application screenshots
└── render.yaml             # Render deployment configuration
```

## Data Storage

The app reads and writes JSON files in the project root:

- `data.json` stores the `students` array.
- `log.json` stores the `logs` array.

The files are created automatically if they do not exist. Because this project uses file-based storage, it is well suited to demos and local use. Concurrent requests or multiple app instances may overwrite changes, and a database should be used for production deployments.

## Screenshots

![Library login screen](docs/screenshots/login-demo.png)

![Student list dashboard](docs/screenshots/student-list-demo.png)

![Student details screen](docs/screenshots/student-view-demo.png)

## Deployment

The repository includes `render.yaml` for a Render web service. The configured start command is `npm start`, and the application uses `PORT` when supplied by the hosting environment.

## Production Notes

This project is an educational/demo application. Before using it in production:

- Replace the demo login with authenticated user accounts.
- Add authorization and role-based access.
- Validate and sanitize all submitted input.
- Move persistence to a database.
- Add automated tests and error handling.
- Use environment-specific configuration and secrets.

## License

This project is provided for educational and demonstration purposes.
