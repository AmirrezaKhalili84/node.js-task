# Exercise 2: Extend Express.js with Modern JavaScript

This project implements the Chapter 2 exercise from *The Complete Developer*.

## Requirements

- Node.js
- npm

## Install

Open a terminal in this project folder and run:

```bash
npm install
```

## Run

```bash
npm start
```

The server listens on port 3000.

## Endpoints

- `GET http://localhost:3000/hello` — returns `Hello World!`
- `GET http://localhost:3000/api/names` — fetches users from the book's API and displays each user's ID and name.

## Main concepts demonstrated

- Native ES Modules: `import` and `export`
- `type: "module"` in `package.json`
- Arrow functions
- Async functions and `await`
- `try...catch` error handling
- `Array.map()` and `Array.join()`

The `/api/names` endpoint requires an internet connection to reach the external API.
