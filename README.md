<div align="center">

# 📝 ThinkBoard

**A simple, fast note-taking app built with the MERN stack.**

Create, read, update and delete notes, with Redis-backed rate limiting to protect the API.

[**Live demo →**](https://thinkboard-4krh.onrender.com/)

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-DaisyUI-06B6D4?logo=tailwindcss&logoColor=white)
![Render](https://img.shields.io/badge/Deployed_on-Render-46E3B7?logo=render&logoColor=white)

<sub>Hosted on Render's free tier: the first visit can take about a minute while the server wakes up.</sub>

</div>

---

## Features

- **Notes CRUD:** create, view, edit and delete notes, each with a title and content
- **Newest first:** notes are listed by creation date, with timestamps from MongoDB
- **Safe deletes:** deleting asks for confirmation first
- **Rate limiting:** 100 requests per minute per IP, using Upstash Redis with a sliding window. When the limit is hit, the app shows a friendly "slow down" screen instead of failing silently.
- **Feedback:** toast notifications when notes are created or deleted, and when something goes wrong
- **Responsive UI:** Tailwind CSS with DaisyUI's *forest* theme

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, Tailwind CSS 3, DaisyUI, lucide icons, react-hot-toast |
| Backend | Node.js, Express 5, Mongoose |
| Data | MongoDB (Atlas), Upstash Redis for rate limiting |
| Tooling | oxlint, nodemon, Postman collection |
| Hosting | Render (one web service serves the API and the built frontend) |

## How it works

```
Browser ──► Express (Render)
             ├─ rate limiter (Upstash Redis, per IP)
             ├─ /api/notes  ──► Mongoose ──► MongoDB Atlas
             └─ /           ──► React app (frontend/dist, production only)
```

In development, the React app runs on Vite (`localhost:5173`) and calls the API on `localhost:3000`, with CORS allowing only the Vite origin. In production, Express serves the built React app and the API from the same origin, so no CORS is needed.

## API

Base path: `/api/notes`

| Method | Endpoint | Body | Description |
|---|---|---|---|
| `GET` | `/api/notes` | | All notes, newest first |
| `GET` | `/api/notes/:id` | | One note |
| `POST` | `/api/notes` | `{ "title", "content" }` | Create a note |
| `PUT` | `/api/notes/:id` | `{ "title", "content" }` | Update a note |
| `DELETE` | `/api/notes/:id` | | Delete a note |

Every endpoint returns `429` when the rate limit is exceeded. A Postman collection is in [`.postman/`](.postman).

## Getting started

**Prerequisites:** Node.js 20.19 or later (needed by Vite 8), a MongoDB connection string (for example a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster), and a free [Upstash](https://upstash.com) Redis database.

```bash
git clone https://github.com/MinazurRahman/ThinkBoard.git
cd ThinkBoard
```

Create `backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
UPSTASH_REDIS_REST_URL=your_upstash_rest_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_rest_token
PORT=3000
NODE_ENV=development
```

Run the backend and the frontend in two terminals:

```bash
# terminal 1
cd backend
npm install
npm run dev        # API on http://localhost:3000

# terminal 2
cd frontend
npm install
npm run dev        # app on http://localhost:5173
```

## Deploying to Render

The root `package.json` builds and starts everything as one service:

| Setting | Value |
|---|---|
| Build command | `npm run build` (installs both apps and builds the frontend) |
| Start command | `npm start` (starts the Express server) |
| Environment | `MONGO_URI`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `NODE_ENV=production` (Render sets `PORT`) |

## Known limitations

- **No user accounts yet:** everyone using a deployment shares the same notes.
- **Refreshing a note's page in production** (for example `/note/123`) returns a 404, because the server has no fallback route for the single-page app yet. Navigating from the home page works.

## Roadmap

- User accounts, so each person has their own notes
- A server-side fallback route, so deep links survive a refresh
- Search and tags for notes

## Project structure

```
ThinkBoard/
├── backend/
│   └── src/
│       ├── config/        MongoDB connection, Upstash rate limiter
│       ├── controllers/   notes CRUD
│       ├── middleware/    rate limiting
│       ├── models/        Note schema
│       ├── routes/        /api/notes
│       └── server.js
├── frontend/
│   └── src/
│       ├── pages/         Home, Create, Note detail
│       ├── components/    Navbar, NoteCard, empty and rate-limited states
│       └── lib/           Axios instance, helpers
└── package.json           build and start scripts for Render
```

## License

ISC, as declared in `package.json`.

## Author

**Minazur Rahman Minhaz** · [GitHub](https://github.com/MinazurRahman) · [LinkedIn](https://www.linkedin.com/in/minazur-rahman-290131239/)
