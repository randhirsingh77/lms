# LMS client

This is the frontend of my LMS. I built it with React 19 and Vite; it is the
single-page app students and instructors actually see — browsing and buying
courses, watching lectures, tracking progress, and managing courses from the
admin side. The Express API it talks to lives in `../server`, and the root
README covers the whole platform and its configuration.

## Stack

- React 19 + Vite 6
- Redux Toolkit (including RTK Query) for state and API calls
- React Router 7 for routing
- Tailwind CSS 4 with Radix-based UI components (`src/components/ui`)

## Pages

Routes are defined in `src/App.jsx`, grouped by who they are for:

- **Auth** — login, signup, forgot/reset password, and change password
  (`src/pages`, with a shared auth layout in `src/pages/auth`).
- **Student** — the home page with course listing, course search and detail,
  my learning, the course progress player (only for purchased courses),
  profile, tests and test results, live sessions, certificates, and the
  public instructor and student profile pages (`src/pages/student`).
- **Admin / instructor** — dashboard, course and lecture management, course
  tests and attempts, live sessions per course, and the doubts inbox
  (`src/pages/admin`).

Protected routes live in `src/components/ProtectedRoutes.jsx` and
`PurchaseCourseProtectedRoute.jsx`; the server enforces the same rules, so
hiding a page here is never the only check.

## Talking to the API

All server calls go through the RTK Query slices in `src/features/api`
(auth, course, purchase, course progress, certificate, doubts, quiz, test
and live session). Each slice builds its base URL as
`VITE_API_URL + "/api/v1/..."`, so `VITE_API_URL` is just the API origin —
no trailing slash and no `/api` path. Copy `.env.example` to `.env` and set
it there; locally that is `http://localhost:3000`.

## Run it

```bash
cd client
npm install
npm run dev
```

Other scripts: `npm run build` (production build), `npm run preview`
(serve the build locally) and `npm run lint`.

## Deployment

I deploy this client on Vercel. `vercel.json` rewrites every route to
`/index.html` so client-side routing works on refresh and deep links.
