Synek is a coaching and training management platform designed to connect athletes and coaches. The architecture is built to provide real-time updates, secure data boundaries based on user roles, and seamless integrations with third-party fitness platforms like Strava.

## Tech Stack
- **Frontend:** React Router v7 (SSR/SPA), React, Tailwind CSS, shadcn/ui.
- **Data Fetching/State:** React Query (TanStack Query) for remote state, local storage for some UI preferences.
- **Backend & Database:** Supabase (PostgreSQL), Row Level Security (RLS) for authorization.
- **Serverless Compute:** Supabase Edge Functions (Deno) for webhooks and background jobs.
- **Background Jobs:** `pg_cron` extension in PostgreSQL.