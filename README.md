# AgroConnect

AgroConnect is a responsive crop health and agricultural support web application for Ghanaian farmers and agricultural professionals. It provides a shared space for reporting crop problems, discussing field observations, publishing farming news, and sharing expert recommendations.

The project is built with React and Vite and uses browser local storage as a front-end data source. It can be explored without a separate database or backend.

## Features

### Public experience
- Landing page with agricultural highlights and recent activity
- Public crop reports and community discussion
- Agricultural news and article detail pages
- About page describing the AgroConnect platform
- Registration and login

### Farmer workspace
- Submit crop reports with photos, location, crop type, symptoms, and start date
- Edit or delete submitted reports
- Track report status and view expert feedback
- Participate in community conversations
- Read agricultural news and expert recommendations
- Manage a farmer profile

### Professional/admin workspace
- Overview of farmers, reports, news, comments, and pending reviews
- Review, update, and manage crop reports
- Publish and manage agricultural news
- Create and maintain expert recommendations
- Moderate community discussions
- Manage the professional profile

## Demo accounts

All demo passwords are `password123`.

| Role | Email |
|---|---|
| Farmer | `farmer@agroconnect.demo` |
| Agricultural professional | `expert@agroconnect.demo` |

Additional sample farmers and professionals are available in `src/data/users.js`.

## Technology stack

- React 19
- Vite
- React Router
- Tailwind CSS 4
- Lucide React icons
- Browser Local Storage
- ESLint

## Getting started

### Prerequisites
- Node.js 18 or newer
- npm

### Installation

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Open the local URL printed by Vite, typically `http://localhost:5173`.

### Build for production

```bash
npm run build
```

The production files are generated in `dist/`.

### Preview a production build

```bash
npm run preview
```

### Run lint checks

```bash
npm run lint
```

## Project structure

```text
src/
  assets/             Images used by the application
  components/
    common/           Shared cards, dialogs, uploads, and UI components
    layout/           Public, dashboard, and protected layouts
  context/            Authentication and application state
  data/               Seed users, reports, comments, news, and recommendations
  pages/
    admin/            Professional dashboard and management pages
    auth/             Login and registration pages
    farmer/           Farmer dashboard and tools
    public/           Public landing, news, community, and about pages
    shared/           Report details shared across roles
  utils/              Local storage helpers
```

## Data and persistence

AgroConnect currently runs entirely in the browser:

- Seed data is stored in `src/data/`
- Application changes are persisted under the `agroconnect.*` namespace in local storage
- User sessions are stored locally
- Resetting browser storage removes locally created users, reports, comments, news, and recommendations and restores the seed data

This approach is suitable for a prototype or demonstration. Authentication, uploaded images, and application data are not secured or shared by a production backend.

## Routes

| Area | Example routes |
|---|---|
| Public | `/`, `/about`, `/community`, `/news` |
| Authentication | `/login`, `/register` |
| Farmer | `/farmer/dashboard`, `/farmer/reports/new`, `/farmer/my-reports`, `/farmer/community` |
| Professional | `/admin/dashboard`, `/admin/reports`, `/admin/news`, `/admin/recommendations` |

## Future improvements

Potential next steps for a production version include:
- Backend APIs and a database
- Secure server-side authentication and role management
- Image storage and crop disease image analysis
- Real-time notifications and messaging
- Search, filtering, pagination, and report status workflows
- Automated tests and deployment configuration

## License

No license has been specified for this project yet.
