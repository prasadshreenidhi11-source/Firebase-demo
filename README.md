# Firebase Auth and Student Manager

> Sign up, verify your email with a one-time code, then manage student records.

![Stack](https://img.shields.io/badge/Built_with-React-61DAFB?style=for-the-badge)

## Preview

![Firebase Auth and Student Manager hero section](docs/hero.jpg)

## About

A full-stack practice project covering authentication and create, read, update and delete operations.

## Features

- Email and password sign up and login
- Email verification with a one-time code sent through Resend
- Add, edit, list and delete students in Firestore
- Express API under `/api/students` and `/api/auth`

## Tech stack

React · Vite · Express · Firebase Auth · Firestore · Resend

## Run it locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/prasadshreenidhi11-source/Firebase-demo.git
cd Firebase-demo
npm install
node server.js   # API
npm run dev      # website, in a second terminal
```

Then open http://localhost:5173.

## Environment variables

Create a `.env` file with:

```ini
RESEND_API_KEY=
```

## Note

You need your own Firebase project and service account credentials. Keep them in environment variables, never in the repository.

## Author

**Shreenidhi Prasad** · [GitHub](https://github.com/prasadshreenidhi11-source)
