# JOBJAB: Job Matching Platform (Frontend)

React frontend for the **JOBJAB** job matching platform. Connects **Candidates** and **Employers** with personalized match scoring, skill-gap analysis, application tracking, interview scheduling, and an employer analytics workspace.

## Live Application

- **Frontend:** https://jobjab-one.vercel.app
- **Backend API:** https://jobjab-api.onrender.com

## Overview

Built with **React 19**, **Vite 8 (Rolldown)**, **TailwindCSS v4**, **React Router v7**, **TanStack React Query v5**, and **custom CSS**, featuring route-based lazy loading across 19 pages, vendor chunk splitting, and `httpOnly` cookie-authenticated API calls via Axios.

## Features

### Authentication and Role Switching
- Sign up and login with `httpOnly` cookie session handling and automatic 401 token refresh (`AuthContext.jsx`, `apiClient.js`)
- Protected routes separated by role (`candidate` and `employer`)
- Multi-role support for switching between Candidate and Employer views

### Candidate Interface
- **Home and All Jobs:** Browse recommended and filterable jobs with personalized Match Score badges, salary range popover (`SalaryPopover`), and active filter chips (`FilterChips`)
- **Job Detail:** View responsibilities, requirements, and matched vs. missing skill and experience breakdown (`MatchModal`)
- **Apply:** Submit job applications with editable profile snapshots, cover letter, PDF resume upload (`ResumeUploader`), and embedded **Google Docs Viewer** PDF preview
- **Application Status:** Track submitted application progress, status history, interview dates, and submitted resume previews
- **Profile and Favorites:** Manage skills, experience, education, client-side cropped avatar (`AvatarUploader`), and saved jobs

### Employer Interface
- **Dashboard:** Overview cards, today's tasks/action items (`ActionItems`), and interactive interview schedule (`EmployerCalendar`)
- **My Jobs:** Create, edit, toggle status, and manage job postings
- **Applicants:** Two-column applicant review workspace powered by a single-request bulk API (`/api/employer/applications/all`) with candidate snapshot details, match scores, resume preview, and status/interview date updates
- **Analytics:** Visual hiring metrics and charts (`Recharts`) with **CSV report export**
- **Company Profile:** Manage employer info and cropped company logo (`CompanyLogoUploader`)

## Performance and Architecture Highlights

- **Route-Based Code Splitting:** All 19 route-level pages are lazy-loaded (`React.lazy` + `Suspense`), keeping initial public page bundles lightweight (e.g., `Landing` ~0.96 kB gzipped JS) and isolating heavy visualization libraries (`charts` vendor chunk ~111.9 kB gzipped) to the Analytics route.
- **Vendor Chunk Grouping (Rolldown):** Splits dependencies into `react-vendor`, `charts`, `ui-vendor`, and `media-vendor` in `vite.config.js` for long-term browser caching.
- **Client-Side Caching:** TanStack React Query (`staleTime: 60s`, `gcTime: 5 min`) paired with the consolidated employer bulk endpoint delivers instant `0ms` client cache hits when navigating across pages.

## Technology Stack

- **Core:** React 19.2, Vite 8.0 (Rolldown bundler), React Router v7 (`react-router-dom`)
- **Data and State:** TanStack React Query v5 (`@tanstack/react-query`), Axios (`src/lib/apiClient.js`), React Context (`AuthContext`, `FavoritesContext`)
- **Styling and UI:** Custom CSS stylesheets (`src/styles/`), TailwindCSS v4 (`@tailwindcss/vite`), Shadcn / Radix UI (`@radix-ui/react-select`, `radix-ui`)
- **Visualization and Media:** Recharts, Lucide React, Sonner (toasts), `react-calendar`, `react-easy-crop`, Google Docs Viewer (embedded PDF preview)
- **Deployment and Telemetry:** Vercel (`vercel.json`), `@vercel/speed-insights`

## Application Routes

### Public Routes
| Route | Page | Description |
|-------|------|-------------|
| `/` | `Landing` | Landing page |
| `/login` | `Login` | User sign in |
| `/signup` | `Signup` | New account registration |
| `/about` | `About` | Platform information |

### Candidate Routes (`ProtectedRoute requiredRole="candidate"`)
| Route | Page | Description |
|-------|------|-------------|
| `/home` | `Home` | Personalized job recommendations |
| `/all-jobs` | `AllJobs` | Full job catalog with filters |
| `/favorite` | `Favorite` | Saved jobs |
| `/status` | `AppStatus` | Submitted application tracker |
| `/profile` | `Profile` | Candidate profile overview |
| `/profile/edit` | `Edit` | Edit profile, skills, experience, education |
| `/job/:id` | `JobDetail` | Job details and match score breakdown |
| `/job/:id/apply` | `Apply` | Job application form |

### Employer Routes (`ProtectedRoute requiredRole="employer"`)
| Route | Page | Description |
|-------|------|-------------|
| `/employer/dashboard` | `EmployerDashboard` | Employer overview, action items, and calendar |
| `/employer/jobs` | `EmployerJobs` | Manage job postings |
| `/employer/applicants` | `EmployerApplicants` | Review applicants across jobs |
| `/employer/analytics` | `EmployerAnalytics` | Hiring analytics, charts, and CSV export |
| `/employer/profile` | `EmployerProfile` | Company profile view |
| `/employer/profile/edit` | `EmployerProfileEdit` | Edit company profile and logo |
| `/employer/about` | `EmployerAbout` | Employer platform info |
| `/employer/jobs/:jobId/applicants` | `JobApplicantsRedirect` | Redirects to `/employer/applicants?job=:jobId` |

## Project Structure

```text
frontend/
├── public/                        # Static images and SVG assets (5 active files)
├── src/
│   ├── App.jsx                    # Candidate layout and tabbar
│   ├── EmployerApp.jsx            # Employer layout and tabbar
│   ├── main.jsx                   # Router, 19 lazy-loaded routes, providers
│   ├── components/                # Shared UI, uploaders, modals, calendar, employer widgets
│   ├── context/                   # AuthContext, FavoritesContext
│   ├── hooks/                     # Custom hooks and React Query hooks
│   ├── lib/                       # apiClient.js (Axios), queryClient.js, utils.js
│   ├── pages/                     # Route-level page components
│   ├── styles/                    # Global, candidate, employer, and component CSS
│   └── utils/                     # API helpers, image cropping, formatting utilities
├── .env.example
├── index.html
├── package.json
├── vercel.json
└── vite.config.js
```

## Getting Started

### Prerequisites
- Node.js 18+
- Backend API running locally or accessible via `VITE_API_URL`

### Installation

```bash
git clone https://github.com/SUPAGORN0306/jobjab.git
cd jobjab
npm install
```

### Configuration

Create a `.env` file in `frontend/`:

```env
VITE_API_URL=http://localhost:5000
```

> In development, `vite.config.js` also proxies `/api` requests to `http://localhost:5000`.

### Available Scripts

```bash
npm run dev      # Start Vite dev server (http://localhost:5173)
npm run build    # Production build to dist/
npm run preview  # Preview production build locally
npm run lint     # Run ESLint
```

## Production Deployment

Pushing to `main` triggers automatic deployment on Vercel. Set `VITE_API_URL=https://jobjab-api.onrender.com` in the Vercel project environment variables.

## Author

Supagorn ([@SUPAGORN0306](https://github.com/SUPAGORN0306))

## License

This project is licensed under the MIT License.
