# Server

I built this as the API behind my LMS: an Express app that handles users, courses, lectures, purchases, progress, and the extra learning features I added around them — certificates, quizzes, proctored tests, doubts, and live sessions. It talks to MongoDB through Mongoose.

## Run it

```bash
cd server
npm install
npm run dev    # nodemon index.js
# or
npm start      # node index.js
```

The API listens on `PORT`, which defaults to 3000. `GET /health` is a cheap liveness probe — it answers `{ "status": "ok" }` without touching the database.

I keep every secret and setting in `server/.env` (never committed). The full list of variables, and what each one does, is in the Configuration table in the [root README](../README.md); `server/.env.example` is the template to copy.

## API mounts

Everything lives under `/api/v1`, mounted in `index.js`:

| Mount | What it covers |
|---|---|
| `/api/v1/user` | Registration, login, profile, password reset |
| `/api/v1/course` | Courses and their lectures |
| `/api/v1/purchase` | Stripe checkout and purchase records |
| `/api/v1/progress` | Lecture completion and course progress |
| `/api/v1/media` | Media uploads |
| `/api/v1/certificate` | Course certificates and public verification |
| `/api/v1/doubt` | Student doubts on lectures |
| `/api/v1/quiz` | Lecture quizzes |
| `/api/v1/test` | Proctored tests |
| `/api/v1/live-session` | Live sessions for enrolled students |

One route is special: `/api/v1/purchase/webhook` is parsed as a raw JSON body before the normal JSON parser runs, because Stripe needs the exact bytes to verify its signature.

## How I organised it

```
index.js       App setup: CORS allow-list, rate limits, mounts, error handler
routes/        One router per area above (user, course, purchase, ...)
controllers/   The handler logic behind each router
models/        Mongoose models: user, course, lecture, category,
               coursePurchase, courseProgress, certificate, doubt,
               quiz + quizAttempt, test + testAttempt, liveSession
middlewares/   isAuthenticated, isInstructor, sanitize, validateIds
database/      The MongoDB connection
utils/         cloudinary + r2 (uploads), generateToken, mailer,
               multer, publicProfile, validateEnv, certificateEligibility
scripts/       seed-demo.js (npm run seed:demo)
```

A few choices worth knowing:

- **Auth** is a JWT in a cookie, checked by `isAuthenticated`; instructor-only actions also pass through `isInstructor`.
- **Rate limits** are layered: a generous ceiling for the whole API, a strict one on login/register that only counts failed attempts, and tight hourly budgets on the password-reset flow.
- **CORS** only allows credentialed requests from an allow-list of origins (localhost dev defaults plus the configured client origins).
- **Uploads** go through Multer, then to Cloudinary — or to Cloudflare R2 when its variables are set (see the root README's Configuration table).
- **Errors** always come back as JSON with a safe message; stack traces stay in the server log.

## Stack

Node.js (ES modules), Express 4, Mongoose, Stripe, Cloudinary, Nodemailer, Multer, Helmet, and express-rate-limit.
