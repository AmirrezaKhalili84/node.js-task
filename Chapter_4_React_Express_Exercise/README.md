# Chapter 4 — React + Express

## Install
```bash
npm install
```

## Compile TypeScript
```bash
npx tsc
```
This generates `index.js` and `routes.js` beside the TypeScript files.

## Run
```bash
node index.js
```
Or run `npm start` after compiling.

## Browser routes
- React interface: http://localhost:3000/components/weather
- Hello: http://localhost:3000/hello
- Weather API: http://localhost:3000/api/weather/96815
- Names API: http://localhost:3000/api/names

The counter becomes 1 after the React component mounts. Click the heading to increment it.

This follows the book's learning exercise, which loads React, ReactDOM, and Babel Standalone from a CDN. The book notes that in-browser Babel transpilation is for experimentation, not production.
