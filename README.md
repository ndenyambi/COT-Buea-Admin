# COT-Buea Admin Dashboard

Admin dashboard for the College of Technology, University of Buea (COT Buea) student information system. This is where staff manage faculties, departments, course uploads, and student registration/fee data — the backend-office counterpart to the student-facing [COT-Buea-Client](https://github.com/ndenyambi/COT-Buea-Client) portal.

Part of a three-repo suite, all under [ndenyambi](https://github.com/ndenyambi):

- **[COT-Buea-Server](https://github.com/ndenyambi/COT-Buea-Server)** — Laravel API, the shared backend for both the client portal and this admin app
- **[COT-Buea-Client](https://github.com/ndenyambi/COT-Buea-Client)** — student-facing registration/results portal
- **COT-Buea-Admin** (this repo) — staff dashboard

## What it does

Staff use this dashboard to:

- Manage faculties and departments (`src/components/Admin/Faculty.jsx`)
- Upload and manage course lists per level/semester (`UploadCourses.jsx`)
- Review student registration data, course registrations, and final results
- Handle student accounts, fee payments, and transaction records (`src/components/Account/*`)
- Export records to Excel (`xlsx` + `Excel.jsx` / `Exports.js`)
- Manage admin passwords and access

The student-facing registration flow (multi-step forms under `src/components/Registration/`) and account area (`src/components/Account/`) live in this same codebase alongside the admin tools — in practice this repo covers both the staff dashboard and parts of the student self-service UI, with `ProtectedRoutes.jsx` gating access by role.

## Tech stack

- **React 17** (Create React App, `react-scripts` 4)
- **Material-UI** (`@material-ui/core` v4 and `@mui/material` v5 — both present, a holdover from a UI library migration)
- **React Router v5** for navigation
- **Axios** for API calls to the COT-Buea-Server Laravel backend
- **SweetAlert** for confirmation dialogs, **react-loader-spinner** for loading states
- **xlsx** for exporting tabular data (results, fee records) to Excel

## Architecture

```mermaid
flowchart LR
    subgraph Admin["COT-Buea-Admin (this repo)"]
        A1[Faculty/Department Management]
        A2[Course Upload]
        A3[Student Records & Fees]
        A4[Excel Export]
    end

    subgraph Server["COT-Buea-Server (Laravel API)"]
        S1[Sanctum Auth]
        S2[Faculties/Departments]
        S3[Courses]
        S4[Student Registrations]
        S5[(MySQL)]
    end

    Admin -- "axios + Sanctum CSRF cookie" --> Server
    S1 --> S5
    S2 --> S5
    S3 --> S5
    S4 --> S5

    Client["COT-Buea-Client\n(student portal)"] -- shares backend --> Server
```

Authentication goes through Laravel Sanctum's CSRF-cookie flow — the frontend first hits `/sanctum/csrf-cookie` on the server, then authenticates, which is why `axios.defaults.withCredentials` shows up in the admin components talking to the API.

## Local setup

```bash
git clone https://github.com/ndenyambi/COT-Buea-Admin.git
cd COT-Buea-Admin
npm install
npm start
```

Runs on `http://localhost:3000`. You'll need [COT-Buea-Server](https://github.com/ndenyambi/COT-Buea-Server) running locally (by default expected at `http://localhost:8000`) for the dashboard to actually load data — see that repo's README for backend setup.

## Environment variables

This app was built as a straight Create React App project without a `.env`-driven config layer — API URLs are set directly in the axios calls inside each component (mostly pointed at `localhost:8000`). If you're adapting this for your own deployment, the practical move is to introduce a `REACT_APP_API_URL` variable and swap the hardcoded URLs for `process.env.REACT_APP_API_URL`, e.g.:

```
REACT_APP_API_URL=https://your-cot-buea-server.example.com
```

## Deployment

This is a static React build once bundled (`npm run build`), so it can be hosted for free on Vercel or Netlify — but it's only useful once pointed at a running instance of COT-Buea-Server, since every admin feature depends on that API.

**Deploying to Vercel (free tier):**

1. Push the repo to GitHub (already done).
2. Go to [vercel.com/new](https://vercel.com/new), import `ndenyambi/COT-Buea-Admin`.
3. Framework preset: Create React App (auto-detected).
4. Add an environment variable for the API URL if you've made the change described above (`REACT_APP_API_URL`).
5. Deploy — Vercel builds with `npm run build` and serves the `build/` folder.

**Deploying to Netlify (free tier):** same flow — import the repo, build command `npm run build`, publish directory `build`.

Either way, COT-Buea-Server needs to be reachable at the URL you configure (see that repo's deployment guide for hosting the Laravel API on Railway or Render free tier).

---

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com)
