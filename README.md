# Campus Notice Board

A small Node.js HTTP API for reading campus club notices.

## Requirements

- Node.js 18 or later
- npm (included with Node.js)

## Set up

Clone the repository and change into its directory:

```sh
git clone <repository-url>
cd <repository-directory>
```

Replace the placeholders with this repository's URL and directory name. This
project has no external dependencies, so an install step is not required.

## Run

```sh
npm start
```

The server listens on `http://localhost:3000` by default. Set the `PORT`
environment variable to use a different port.

## Test

```sh
npm test
```

## Endpoints

- `GET /notices` returns the current notices as JSON.
- `GET /health` returns `{"status":"ok"}`.
