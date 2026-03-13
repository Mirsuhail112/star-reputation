# Star Reputation – Google Review Booster

## Overview

A complete SaaS web application that helps businesses increase Google reviews and collect negative feedback privately through QR codes.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/star-reputation)
- **Backend**: Express 5 (artifacts/api-server)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (zod/v4), drizzle-zod
- **API codegen**: Orval (from OpenAPI spec)
- **Email**: Nodemailer
- **Auth**: Session-based (express-session + bcryptjs)
- **Charts**: Recharts

## Features

1. **QR Review Funnel** — Customers scan QR → 4-5 stars → Google review link; 1-3 stars → Private feedback form
2. **Admin Dashboard** — Overview analytics, charts, business management
3. **Business Management** — Add/edit/delete businesses, unique QR codes per business
4. **QR Generator** — Generate QR codes for Google, Facebook, Instagram, YouTube, custom URLs
5. **Analytics** — Per-business and overall stats (scans, ratings, conversion ratio)
6. **Feedback Management** — View all negative feedback per business
7. **Email Alerts** — Auto-email to business owner on negative feedback (requires SMTP config)

## Default Admin Credentials

- **Email**: admin@starreputation.com
- **Password**: admin123

## Demo Business

- **Business Code**: DEMO001
- **Review URL**: `https://[domain]/review?id=DEMO001`

## Structure

```text
artifacts/
├── api-server/         # Express API server
│   ├── src/routes/     # auth, businesses, scans, feedback, analytics
│   └── src/lib/        # nanoid, mailer utilities
└── star-reputation/    # React + Vite frontend
    └── src/pages/      # login, dashboard, businesses, analytics, feedback, generator, review
lib/
├── api-spec/           # OpenAPI spec + Orval codegen config
├── api-client-react/   # Generated React Query hooks
├── api-zod/            # Generated Zod schemas from OpenAPI
└── db/                 # Drizzle ORM schema + DB connection
    └── src/schema/     # businesses, scans, feedback, users tables
```

## Environment Variables

- `DATABASE_URL` — PostgreSQL connection string (auto-provisioned by Replit)
- `SESSION_SECRET` — Session secret (defaults to built-in value)
- `SMTP_HOST` — SMTP server for email alerts (optional)
- `SMTP_PORT` — SMTP port (optional, defaults to 587)
- `SMTP_USER` — SMTP username (optional)
- `SMTP_PASS` — SMTP password (optional)

## API Routes

All routes are prefixed with `/api`

- `POST /auth/login` — Admin login
- `POST /auth/logout` — Logout
- `GET /auth/me` — Current user
- `GET /businesses` — List businesses
- `POST /businesses` — Create business
- `GET /businesses/:id` — Get business
- `PUT /businesses/:id` — Update business
- `DELETE /businesses/:id` — Delete business
- `GET /businesses/code/:code` — Public: get business by code (for QR funnel)
- `GET /businesses/:id/analytics` — Business analytics
- `GET /analytics/overview` — Overall analytics
- `POST /scans` — Record a QR scan
- `GET /scans/business/:id` — Get scans for business
- `POST /feedback` — Submit negative feedback
- `GET /feedback/business/:id` — Get feedback for business
