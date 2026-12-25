# SkillHub Frontend

React single-page app for the [SkillHub Learning Platform](https://github.com/Ali-Ragab214/skill-hub-learning-platform) backend: a courses platform with students, instructors and admins.

## What it is

A Vite + React app that talks to the SkillHub REST API. It has three signed-in areas plus a public catalogue:

- **Public** — landing page with the published course catalogue, a course detail page, and free preview lessons.
- **Student** (`/student/...`) — dashboard, my courses, course details, lesson viewer with per-lesson "mark complete" progress tracking, course reviews, profile.
- **Instructor** (`/instructor/...`) — dashboard with course/enrollment/revenue stats, my courses, and a course content editor for sections and lessons (create, edit, delete).
- **Admin** (`/admin/...`) — dashboard, user list, course list.

Routes are declared in `src/main.jsx`; `/student`, `/instructor` and `/admin` are wrapped in `ProtectedRoute`, which redirects to `/login` when there is no token or the role does not match. Auth state (token + user) lives in a Zustand store persisted to `localStorage` (`src/store/authStore.js`).

Public sign-up always creates a **student** account. Instructor and admin accounts are not created by the sign-up form.

## Stack

| Concern | Technology |
|---|---|
| UI | React 19 |
| Build tool / dev server | Vite 8 |
| Routing | React Router 7 (`createBrowserRouter`, lazy routes) |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| State | Zustand |
| HTTP | Axios (`src/services/axiosInstance.js`) |
| Tests | Vitest + Testing Library (`happy-dom`) |
| Linting | ESLint 10 |

## Requirements

- Node.js `^20.19.0` or `>=22.12.0` (what Vite 8 requires) and npm.
- The SkillHub backend running somewhere the app can reach (by default `http://localhost:8080`).

## Run it

```bash
npm install
cp .env.example .env
npm run dev
```

The dev server starts on <http://localhost:5173>.

During `npm run dev`, Vite proxies every request under `/api` to `http://localhost:8080` (see `server.proxy` in `vite.config.js`), so with the backend on its default port you do not need to set `VITE_API_URL` at all.

### Backend

The frontend expects the backend at `http://localhost:8080` with these defaults:

- database: PostgreSQL on `localhost:5432/learning_academy`
- `JWT_SECRET` set (the backend refuses to start without it)

See the [backend README](https://github.com/Ali-Ragab214/skill-hub-learning-platform) for its own setup, including the `docker compose` route.

## Environment variables

| Variable | What it does |
|---|---|
| `VITE_API_URL` | Base URL prefixed to every API request (`baseURL` in `src/services/axiosInstance.js`). Leave it empty to call the same origin the app is served from, which is what the dev proxy handles. Set it when the API lives on another host, e.g. `VITE_API_URL=https://api.example.com`. |

`.env.example` is the template; copy it to `.env`. Only variables prefixed with `VITE_` reach the browser bundle, so Vite inlines `VITE_API_URL` at build time: changing it requires a rebuild (or a dev-server restart), not just a page refresh.

`.env` is gitignored; `.env.example` is the committed template.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Vite dev server with HMR on port 5173 |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the built `dist/` locally |
| `npm run lint` | ESLint over the project |
| `npm test` | Vitest, single run |
| `npm run test:watch` | Vitest in watch mode |

## Project structure

```
src/
├── main.jsx              # router: public, student, instructor, admin trees
├── components/           # CourseCard, ReviewSection, ProfilePage, ChatWidget, ui/*
├── hooks/                # useMyEnrollments
├── layouts/              # MainLayout, StudentLayout, InstructorLayout, AdminLayout
├── pages/                # Home, auth, courses, student, instructor, admin
├── services/             # one Axios module per API area (auth, course, lesson, ...)
└── store/                # Zustand auth store (token + user in localStorage)
```

## Tests

```bash
npm test
```

Vitest with Testing Library, configured in `vite.config.js` (`test` block) and `src/test/setup.js`.

## License

MIT — see [LICENSE](LICENSE).
