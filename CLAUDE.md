# CLAUDE.md

## Project Overview

Revier - Interaktive Bilderkarte (Interactive Image Map). A full-stack web application for placing and managing images and notes on an interactive satellite map. German-language UI.

- **Backend:** Node.js / Express
- **Frontend:** Vanilla JavaScript (no framework), Leaflet.js for mapping
- **Database:** MongoDB via Mongoose
- **Package Manager:** npm

## Common Commands

- `npm start` — Run the server (`node server.js`)
- `npm run dev` — Run with auto-reload (`nodemon server.js`)
- `docker-compose up` — Start app + MongoDB containers

## Project Structure

```
server.js          — Express server entry point, MongoDB connection, route mounting
models/            — Mongoose schemas (Image.js, Note.js)
routes/            — Express route handlers (images.js, notes.js)
utils/             — Validation helpers (coordinate validation)
public/            — Frontend SPA (index.html, JS modules, CSS)
  map.js           — Leaflet map initialization and configuration
  api.js           — Fetch wrapper functions for backend API calls
  imageHandling.js — Image carousel and display logic
  noteHandling.js  — Note creation and editing
  dialog.js        — Modal dialog management
```

## API Endpoints

- `GET/POST /api/images` — List and upload images (multer for file uploads)
- `DELETE /api/images/:id` — Delete an image
- `GET/POST/PATCH/DELETE /api/notes[/:id]` — Note CRUD
- `DELETE /api/deleteAll` — Drop entire database

## Configuration

- `.env` — `PORT=5000`, `MONGODB_URI=mongodb://mongo:27017/revier`
- Default map center: Vienna, Austria (48.0563°N, 15.5536°E)

## Code Conventions

- No linter or formatter configured
- No test framework — there are no automated tests
- No CI/CD pipeline
- Backend uses inline route handlers (no separate controller layer)
- Frontend uses modular vanilla JS files loaded via script tags (no bundler)
- Security middleware: Helmet, xss-clean, express-mongo-sanitize

## Docker

- `Dockerfile` uses Node 14 base image, exposes port 5000
- `docker-compose.yml` runs app + MongoDB with a persistent `mongo-data` volume
