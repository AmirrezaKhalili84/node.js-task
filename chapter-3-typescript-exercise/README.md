# Chapter 3 — Extend Express.js with TypeScript

This project continues the Express server from Chapters 1 and 2 and rewrites it in TypeScript.

## Install
```bash
npm install
```

## Compile TypeScript
```bash
npm run build
```
The TypeScript compiler generates `index.js` and `routes.js` from the `.ts` files.

## Run
```bash
npm start
```
The server listens on port `3000`.

## Endpoints
- `GET http://localhost:3000/hello` — returns `Hello World!`
- `GET http://localhost:3000/api/names` — fetches and formats users from the external API.
- `GET http://localhost:3000/api/weather/96815` — returns a typed weather object.

Example weather response:
```json
{
  "zipcode": "96815",
  "weather": "sunny",
  "temp": 35
}
```

**Note:** The weather route intentionally returns sample/static weather values, as in the book exercise. It does not query a live weather service. The ZIP code comes from the URL.

Run `npm run build` after changing TypeScript files. Node.js executes the generated JavaScript, not the `.ts` files directly.
