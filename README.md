# HunarLink — Connecting Skills with Opportunities

HunarLink is a full-stack, responsive labour marketplace dashboard that connects customers with verified skilled and unskilled workers—including plumbers, electricians, carpenters, painters, masons, cleaners, welders, and HVAC technicians.

## Key Features
- **Three Role-Based Dashboards:** Switch between **Admin**, **Worker**, and **Customer** views backed by server-side role-based access control.
- **Live Overview & Analytics:** Real-time KPIs, monthly booking statistics, cumulative worker registration charts, popular service categories, recent job requests, and activity feeds.
- **Worker Directory & Filtering:** Search workers by name or skill and filter by profession, location, availability, and hourly rate. Includes profile views and privacy-protected contact details.
- **Worker & Customer Management:** Add, edit, verify, and activate/deactivate worker profiles; manage customer records with PII masked from unauthenticated users.
- **Job Requests & Booking Lifecycle:** Create service requests with automatic cost estimation and track status changes across `Pending`, `Accepted`, `In Progress`, `Completed`, and `Cancelled`.
- **Categories, Reviews & Reports:** Manage trade categories, submit ratings that dynamically recalculate worker averages, inspect revenue/status breakdowns, and export category reports to CSV.

## Tech Stack
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Recharts, Lucide Icons
- **Backend:** Express.js, TypeScript (`tsx`)
- **Database & ORM:** PostgreSQL (Cloud SQL), Drizzle ORM
- **Authentication:** Firebase Authentication (Google Sign-In) with server-side ID token verification via `firebase-admin`
