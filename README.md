<p align="center">
  <img src="public/JoblaneLOGO.png" alt="JobLane" height="64" />
</p>

<h1 align="center">JobLane Frontend</h1>

<p align="center">
  The React client for JobLane, a job portal where applicants find and apply for jobs and admins manage listings, users and applications.
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white" />
  <img alt="Redux Toolkit" src="https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
</p>

---

## Overview

JobLane is split into two repositories:

| Repository | Role |
| --- | --- |
| **Job-lane-frontend** (this repo) | React single-page app |
| [job-lane-backend](https://github.com/osamaayub/job-lane-backend) | Express and MongoDB REST API, deployed on Vercel |

The frontend talks to the API at `/api/v1` with a JWT sent in the `Authorization: Bearer` header. Roles are `applicant` and `admin`, and the server enforces them on every protected route.

## Features

**For applicants**
- Browse all jobs, search by title, and filter by category and employment type
- View job details and apply with one click (the resume on your profile is attached)
- Save jobs for later and track applied jobs and their status (pending, accepted, rejected)
- Register with an avatar and resume, edit your profile, and change your password

**For admins**
- Dashboard with totals and a Chart.js chart of jobs, users and applications
- Post new jobs with a company logo
- View, edit and delete any job, user or application
- Change user roles and update application status

**General**
- Lazy-loaded layout and an error boundary with a retry button
- Toast notifications for every API result
- Per-page titles with React Helmet
- Netlify SPA routing through `public/_redirects`

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | React 18 with Vite 4 |
| State | Redux Toolkit (`createAsyncThunk` actions, one slice per domain) |
| Routing | React Router 6 with role-based route guards |
| Forms | React Hook Form with Yup validation |
| UI | Tailwind CSS, Mantine, MUI icons, Framer Motion |
| HTTP | Axios instance in `src/config/server.js` |
| Charts | Chart.js through react-chartjs-2 |

## Project structure

```
src/
├── actions/       # Async thunks: UserActions, JobActions, ApplicationActions, AdminActions
├── slices/        # Redux slices for user, job, application and admin state
├── app/store.js   # Store setup
├── config/        # Axios instance (reads the API base URL)
├── routes/        # All routes and the ProtectedRoute guard
├── pages/         # One file per screen (Jobs, JobDetails, Dashboard, CreateJob, ...)
├── components/    # Navbar, Footer, JobCard, Chart, Pagination, Loader, ...
├── validations/   # Yup schemas
└── hooks/         # useIsMobile
```

## Getting started

**Requirements:** Node.js 18 or newer, and a running copy of [job-lane-backend](https://github.com/osamaayub/job-lane-backend).

```bash
git clone https://github.com/osamaayub/Job-lane-frontend.git
cd Job-lane-frontend
npm install
```

The repo includes an `.npmrc` with `legacy-peer-deps=true`, because `@mantine/carousel` 7 declares a peer dependency on `@mantine/core` 7 while the app uses core 6. Without it, `npm install` stops with a peer dependency error.

Create a `.env` file in the project root:

```env
# Base URL of the API, including /api/v1
VITE_REACT_APP_BACKEND_BASE_URL=https://job-lane-backend.vercel.app/api/v1
```

For local development, point it at your local API instead, for example `http://localhost:5000/api/v1`.

```bash
npm run dev       # start the dev server
npm run build     # production build in dist/
npm run preview   # serve the build locally
npm run lint      # ESLint
```

## Routes

| Path | Access |
| --- | --- |
| `/`, `/jobs`, `/details/:id`, `/about`, `/contact`, `/login`, `/register` | Public |
| `/profile`, `/applied`, `/saved`, `/editProfile`, `/changePassword`, `/deleteAccount`, `/Application/:id` | Signed in |
| `/admin/dashboard`, `/admin/postJob`, `/admin/allJobs`, `/admin/allUsers`, `/admin/allApplications` and edit pages | Admin |

## Deployment

The app is a static build. Any static host works. On Netlify, `public/_redirects` sends every path to `index.html` so deep links load correctly. Set `VITE_REACT_APP_BACKEND_BASE_URL` in the host's environment settings, and add the frontend's URL to the API's `FRONTEND_URL` so CORS allows it.

## Known issues

These are open and listed here so nobody is surprised:

- **Delete account fails.** The client sends `PUT /deleteAccount`, but the API route is `DELETE /deleteAccount`.
- **File uploads may arrive as JSON.** The shared Axios instance sets `Content-Type: application/json`, so Axios can turn `FormData` (company logo, avatar, resume) into JSON. Removing that default header lets the browser set the multipart boundary itself.
- **Route guard does not redirect.** `ProtectedRoute` renders a lowercase `<navigate>` element, so blocked users see an empty page instead of being sent to `/unauthorized`. The server still rejects their requests.
- The token and role are kept in `localStorage`. An httpOnly cookie would be safer against XSS.

## Roadmap

- Fix the issues above
- Server-side pagination and filtering for large job lists
- Email notifications when an application status changes
- Component and end-to-end tests

## Author

**Osama Ayub**, Full-Stack Developer. [Portfolio](https://osamaayubdev.vercel.app) · [GitHub](https://github.com/osamaayub)
