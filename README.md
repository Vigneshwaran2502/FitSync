# FitSync · Gym management

FitSync connects three parts of a gym’s daily work. Administrators manage memberships, trainers plan sessions, and members record their progress. A React client calls an Express API backed by MongoDB.

[Member appointments](backend/routes/appointmentRoutes.js) · [API routes](backend/app.js) · [Client requests](frontend/src/api/axios.js)

## Explore a training session

| Role | What to try | What to check |
| --- | --- | --- |
| Admin | Set up a membership plan and assign a trainer. | The trainer can find the assigned member. |
| Trainer | Choose exercises for that member and set availability. | The plan and available sessions match the intended member. |
| Member | Review the plan, book a session and log progress. | The appointment and fitness metrics appear in the member dashboard. |

The app also supports membership freeze requests, GPS and QR attendance, simulated checkout and an optional Gemini coach. Use test data when exploring checkout.

## Run locally

Use Node.js 22.12 or newer, npm and a running MongoDB instance. Open two terminals in the repository root.

### 1. Start the API

Create `backend/.env` before launching the server. Replace the signing secret with a unique local value.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/fitsync
JWT_SECRET=replace-with-a-long-random-value
PORT=5000
```

```sh
cd backend
npm ci
npm run dev
```

Open [the health endpoint](http://localhost:5000/api/health). Look for `"status": "ok"` before starting the client.

### 2. Start the client

```sh
cd frontend
npm ci
npm run dev
```

Open the URL Vite prints, usually [localhost:5173](http://localhost:5173). The development proxy sends `/api` to port 5000. If the dashboard cannot load, check the health endpoint and the proxy target first.

### Optional integrations

- Set `GEMINI_API_KEY` in the backend environment for the AI coach.
- For Google sign-in, configure `GOOGLE_CLIENT_ID` on the server and `VITE_GOOGLE_CLIENT_ID` in `frontend/.env.local`.
- Set `VITE_API_URL` when the client needs a different API address. Keep database credentials, signing secrets and provider keys out of client variables.

## Production build

Run `npm run build` from `frontend/`. Serve the resulting `dist/` files and route API traffic to the Node service. The development proxy only runs under Vite.

## API reference

The [Express application](backend/app.js) mounts these routes under `/api`.
* `/api/auth` - Authentication & Registration
* `/api/users` - User Management
* `/api/memberships` - Membership Plans
* `/api/subscriptions` - Member Subscriptions
* `/api/trainers` - Trainer Profiles & Availability
* `/api/appointments` - Booking Sessions
* `/api/workouts` - Workout Plans & Logs
* `/api/exercises` - Exercise Dictionary
* `/api/attendance` - GPS & QR Check-ins
* `/api/progress` - Fitness Metrics & Goals
* `/api/notifications` - In-app Notifications
* `/api/reports` - Admin Analytics
* `/api/gemini` - AI Chat

## Scheduled tasks

The backend uses `node-cron` for recurring work such as subscription expiry. A serverless deployment needs a separate scheduler.
