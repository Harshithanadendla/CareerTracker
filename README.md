# CareerTrack

CareerTrack is a full-stack job and internship application tracker. It helps users organize applications, monitor their progress, and keep interview dates and notes in one place.

## Features

- Account registration and sign-in with JWT authentication
- Create, view, update, and delete job applications
- Track application status through Applied, Under Review, Shortlisted, Interview, Selected, and Rejected
- Record job type, location, notes, interview date, and interview round
- Dashboard with status totals, response rate, monthly activity, recent applications, and upcoming interviews
- Application list filtering and detail views

## Technology

- Frontend: React 19, React Router, Vite 8, Tailwind CSS 4, Recharts, and Axios
- Backend: Node.js, Express 5, MongoDB, and Mongoose
- Workspace/package manager: pnpm 12.3.4
- Deployment routing: Vercel configuration in `vercel.json`

## Requirements

- Node.js 20.19 or newer, or 22.12 or newer. Vite 8 requires one of these versions.
- pnpm 12.3.4
- A MongoDB instance, either local or hosted

Install the pinned pnpm version if it is not already available:

```sh
npm install --global pnpm@12.3.4
```

## Local Setup

1. Install dependencies from the lockfile:

   ```sh
   pnpm install --frozen-lockfile
   ```

2. Create `backend/.env` and set the required variables:

   ```dotenv
   MONGODB_URI=mongodb://127.0.0.1:27017
   JWT_SECRET=replace-with-a-long-random-secret
   ```

   For MongoDB Atlas, use the connection URI provided by your cluster. Generate a secret locally, for example with `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`. Keep environment files private; `.env*` files are ignored by Git.

3. Start the frontend and backend together from the repository root:

   ```sh
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000). The API health check is at [http://localhost:5000/api/health](http://localhost:5000/api/health); it reports whether MongoDB is connected.

The Vite development server proxies `/api` requests to `http://localhost:5000` by default. Keep the frontend and backend running in their terminals. If starting them separately, use `pnpm dev:frontend` and `pnpm dev:backend` from the repository root in separate terminals.

## Environment Variables

The backend loads variables from `backend/.env`, then the repository's `.env.development.local`, then the repository's `.env`. Existing process environment variables take precedence over values loaded from files.

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `MONGODB_URI` | Yes | None | MongoDB connection URI |
| `JWT_SECRET` | Yes | None | Secret used to sign authentication tokens |
| `MONGODB_DB_NAME` | No | `careertrack` | Database name |
| `JWT_EXPIRES_IN` | No | `7d` | Token lifetime |
| `PORT` | No | `5000` | Backend HTTP port |
| `CLIENT_ORIGIN` | No | `http://localhost:3000` | Allowed CORS origin or comma-separated origins |
| `VITE_API_URL` | No | `/api` | Frontend API base URL |
| `API_PROXY_TARGET` | No | `http://localhost:5000` | Vite development proxy target; set in the shell before starting Vite |

## Available Commands

Run these commands from the repository root:

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the backend and frontend together |
| `pnpm dev:backend` | Start the backend with nodemon |
| `pnpm dev:frontend` | Start the Vite development server |
| `pnpm build` | Build the frontend for production |
| `pnpm start` | Start the backend in production mode |
| `pnpm test` | Run the backend Node.js test script; tests are expected under `backend/tests/` |

The frontend runs on port `3000`; the backend runs on port `5000` by default.

## API Overview

All endpoints are under `/api`.

| Endpoint | Methods | Access | Purpose |
| --- | --- | --- | --- |
| `/health` | `GET` | Public | API and MongoDB connection status |
| `/auth/register` | `POST` | Public | Create an account |
| `/auth/login` | `POST` | Public | Sign in |
| `/auth/me` | `GET` | Authenticated | Get the current user |
| `/applications` | `GET`, `POST` | Authenticated | List or create applications |
| `/applications/:id` | `GET`, `PUT`, `DELETE` | Authenticated | Read, update, or delete an application |
| `/applications/:id/status` | `PATCH` | Authenticated | Update an application's status |
| `/dashboard/stats` | `GET` | Authenticated | Get dashboard statistics and interview data |

Authenticated endpoints use a bearer token in the `Authorization` header.

## Deployment

The root `vercel.json` defines separate frontend and Express backend services, routing `/api/*` requests to the backend and other requests to the frontend. Configure `MONGODB_URI` and `JWT_SECRET` in the backend deployment environment. The frontend defaults to the same-origin `/api` path, matching the configured rewrite.