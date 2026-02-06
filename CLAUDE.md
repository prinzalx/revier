# CLAUDE.md

## Project Overview

Revier is a German-language web application for uploading, managing, and organizing photos and notes on an interactive satellite map. Users can place images and text annotations at specific coordinates, view image carousels, and visualize GPX tracks for territory boundaries.

## Tech Stack

- **Backend:** Node.js (>=14) with Express.js
- **Database:** MongoDB via Mongoose
- **Frontend:** Vanilla JavaScript with Leaflet.js (map), no framework
- **File Uploads:** Multer
- **Containerization:** Docker + Docker Compose

## Getting Started

### With Docker (recommended)
```bash
docker-compose up
```
This starts both the app (port 5000) and MongoDB (port 27017).

### Without Docker
```bash
npm install
# Ensure MongoDB is running and MONGODB_URI is set in .env
npm run dev    # Development with auto-reload (nodemon)
npm start      # Production
```

### Environment Variables
Defined in `.env`:
- `MONGODB_URI` — MongoDB connection string (default: `mongodb://mongo:27017/revier`)
- `PORT` — Server port (default: `5000`)

## Project Structure

```
server.js              # Express app entry point
models/
  Image.js             # Image schema (url, description, latitude, longitude)
  Note.js              # Note schema (text, latitude, longitude)
routes/
  images.js            # /api/images CRUD endpoints
  notes.js             # /api/notes CRUD endpoints
utils/
  validation.js        # Coordinate validation
public/                # Frontend (served as static files)
  index.html           # Single-page app HTML
  map.js               # Leaflet map setup
  api.js               # API client functions
  imageHandling.js     # Image UI & carousel
  noteHandling.js      # Note UI & editing
  imageUpload.js       # Image upload handler
  dialog.js            # Modal dialog management
  styles.css           # Styling
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/images` | List all images |
| POST | `/api/images` | Upload image (multipart form with coordinates) |
| DELETE | `/api/images/:id` | Delete image |
| GET | `/api/images/location?latitude=&longitude=` | Get images at location |
| GET | `/api/notes` | List all notes |
| POST | `/api/notes` | Create note |
| PATCH | `/api/notes/:id` | Update note text |
| DELETE | `/api/notes/:id` | Delete note |
| DELETE | `/api/deleteAll` | Drop entire database |

## Code Style

- Plain JavaScript (no TypeScript)
- No linter or formatter configured — keep style consistent with existing code
- Use `const`/`let`, avoid `var`
- Express route handlers use async/await with try/catch
- Frontend uses ES module-style files loaded via `<script>` tags (not bundled)

## Testing

No test framework is currently configured. There are no automated tests.

## Important Notes

- Security middleware packages (`helmet`, `express-mongo-sanitize`, `xss-clean`) are listed in package.json but **not used** in server.js
- The `/api/deleteAll` endpoint drops the entire database with no auth — avoid calling it accidentally
- No authentication or authorization is implemented
- Uploaded files are stored in the `public/` directory
- The frontend map defaults to a center point in Austria
