# LMS — Learning Management System

I built this full-stack learning platform: instructors publish courses with video lectures, and students purchase, watch, and track their progress. Built with the MERN stack + Redux Toolkit.

## Features

**Students**
- Browse and open course detail pages
- Purchase courses and access enrolled content
- Watch lectures (React Player) and track course progress
- Personal profile with enrolled courses

**Admin / Instructor**
- Dashboard with course management (add, edit, publish)
- Lecture management per course (create, edit, reorder)
- Rich-text course descriptions (Jodit / Quill editors)
- Sales and course data views (Recharts)

**Platform**
- Authenticated student and admin roles (protected routes on both client and server)
- Dark mode, responsive UI (Tailwind CSS + Radix UI components)

## Tech stack

- **Client:** React, Vite, Redux Toolkit, React Router, Tailwind CSS, Radix UI, Axios
- **Server:** Node.js, Express, MongoDB (Mongoose), authentication middleware with protected routes
- **Media/Content:** React Player for lectures, rich-text editors for course content

## Project structure

```
client/   React + Vite front end (student & admin pages, Redux store)
server/   Express API — users, courses, lectures, purchases, progress
```

## Getting started

```bash
# client
cd client && npm install && npm run dev

# server (separate terminal)
cd server && npm install && node index.js
```

The server expects a MongoDB connection string and related secrets in `server/.env` (see `server/.gitignore` — `.env` is intentionally not committed).

## Configuration

I keep every secret and setting in environment files: the server reads `server/.env`, the client reads `client/.env`. Neither file is committed — copy the matching `.env.example` and fill in real values. Every variable the code reads is listed below; placeholder values only, never real secrets.

| Variable | Required | What it does |
|---|---|---|
| MONGO_URI | Yes | MongoDB connection string. The server refuses to boot without it. |
| SECRET_KEY | Yes | Secret that signs login tokens. Use a long random value — the server warns if it is shorter than 32 characters. |
| PORT | No (default 3000) | Port the API listens on. |
| NODE_ENV | No | Set to `production` for the live deployment — it turns on Secure/SameSite=None session cookies. |
| CLIENT_URLS | No | Deployed client origin(s), comma-separated. Credentialed CORS is limited to this list (plus localhost dev defaults and FRONTEND_URL). |
| FRONTEND_URL | No | Public URL of the client — used for Stripe success/cancel redirects. |
| CLIENT_URL | No | Canonical client origin used for links inside emails (password reset). Falls back to the first CLIENT_URLS entry, then FRONTEND_URL. |
| SMTP_HOST | No | SMTP server for password-reset emails. |
| SMTP_PORT | No (default 587) | SMTP port. |
| SMTP_USER | No | SMTP mailbox / login. |
| SMTP_PASS | No | SMTP password (for Gmail, an app password). |
| MAIL_FROM | No | Sender address for password-reset emails; defaults to SMTP_USER. |
| STRIPE_SECRET_KEY | No | Stripe secret key for payments. Without it, payment endpoints answer 503. |
| WEBHOOK_ENDPOINT_SECRET | No | Stripe webhook signing secret. |
| CLOUD_NAME | No | Cloudinary cloud name for media uploads. Without the Cloudinary set, uploads fail with an error. |
| API_KEY | No | Cloudinary API key for media uploads. |
| API_SECRET | No | Cloudinary API secret for media uploads. |
| CERTIFICATE_HMAC_SECRET | No | Dedicated secret for certificate checksums. Optional — when unset, the server falls back to SECRET_KEY. |
| R2_ACCOUNT_ID | No | Cloudflare R2 account id. Only needed if new lecture videos should upload to R2 instead of Cloudinary. |
| R2_ACCESS_KEY_ID | No | R2 API token access key id (Object Read & Write, one bucket). |
| R2_SECRET_ACCESS_KEY | No | R2 API token secret. |
| R2_BUCKET | No | R2 bucket name. |
| R2_PUBLIC_BASE_URL | No | Public base URL for R2 video playback (custom domain or public bucket URL), no trailing slash. When any of the five R2 variables is missing, uploads keep using Cloudinary. |
| VITE_API_URL | No | Client variable: base URL of the API server, without a trailing slash or `/api` path — the code appends `/api/v1/...` itself. Local development: `http://localhost:3000`. |

Without the SMTP settings, password reset still answers generically but no email is delivered (in development the reset link is printed to the server console instead).

## Status

Portfolio project demonstrating a complete MERN workflow: auth, role-based dashboards, CRUD, media lectures, purchase flow, and progress tracking.
