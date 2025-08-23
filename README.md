# Weather App (React)

A simple React app scaffolded with Create React App. The source lives under [reactapp1](reactapp1/).

You can view the hosted project here - https://know-your-weather-react.netlify.app/

## Quick start

- Requirements: Node.js LTS and npm
- Install and run:
  ```sh
  cd reactapp1
  npm install
  npm start
  ```
- Open http://localhost:3000

## Scripts

Defined in [reactapp1/package.json](reactapp1/package.json):

- Start dev server: `npm start`
- Run tests: `npm test`
- Build for production: `npm run build`
- Eject configuration: `npm run eject` (one‑way)

## Project structure

Key files:

- App entry: [reactapp1/src/index.js](reactapp1/src/index.js)
- Root component: [reactapp1/src/App.js](reactapp1/src/App.js) with styles in [reactapp1/src/App.css](reactapp1/src/App.css)
- Global styles: [reactapp1/src/index.css](reactapp1/src/index.css)
- HTML template: [reactapp1/public/index.html](reactapp1/public/index.html)
- Tests: [reactapp1/src/App.test.js](reactapp1/src/App.test.js), test setup [reactapp1/src/setupTests.js](reactapp1/src/setupTests.js)
- Web vitals reporting: [reactapp1/src/reportWebVitals.js](reactapp1/src/reportWebVitals.js)
- Production build output: [reactapp1/build/](reactapp1/build/)

## Testing

- Run in watch mode:
  ```sh
  cd reactapp1
  npm test
  ```
- Uses Jest and Testing Library (see [reactapp1/src/setupTests.js](reactapp1/src/setupTests.js)).

## Build

- Create an optimized production build:
  ```sh
  cd reactapp1
  npm run build
  ```
- Outputs static assets to [reactapp1/build](reactapp1/build).

## Environment

- Browser support configured via `browserslist` in [reactapp1/package.json](reactapp1/package.json).
- Optional `.env` files (not committed) can be used for configuration.

## Notes

- Customize the UI by editing [reactapp1/src/App.js](reactapp1/src/App.js) and related components under `reactapp1/src/`.
- Static assets in `reactapp1/public/` are served