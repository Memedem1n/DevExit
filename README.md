# DevExit

A marketplace for buying and selling software projects such as SaaS products, mobile apps and e-commerce stores.

Sellers list a project with its revenue and usage metrics. Buyers explore the listings, save them to a watchlist, sign an NDA, make offers and talk to the seller in chat. This repository is an MVP built with the Next.js App Router.

## Features

- **Listings:** project pages with price, monthly revenue, growth, churn, LTV, ARPU, monthly active users, tech stack and the assets included in the sale
- **Explore:** a browsable catalogue of published projects
- **Offers:** fixed-price listings and listings that accept offers
- **NDA flow:** buyers sign an NDA before sensitive project data is shown
- **Watchlist:** save projects to follow them later
- **Chat and notifications:** messaging between buyer and seller, with in-app notifications
- **Dashboard:** add and manage listings, with activity and stats endpoints
- **Revenue verification (prototype):** endpoints that take a RevenueCat or Adapty key; the figures they return are simulated for now
- **Accounts:** Google sign-in through NextAuth, plus email and password endpoints with bcrypt hashing

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, Framer Motion, Lucide icons |
| Data | Prisma ORM with SQLite |
| Auth | NextAuth with the Prisma adapter, bcryptjs |
| Forms and state | React Hook Form, Zod, Zustand |

## Project structure

```text
prisma/            # schema.prisma, seed.js
src/app/           # pages: explore, project/[slug], dashboard, chat, pricing, profile/[id], login, register
src/app/api/       # routes: auth, projects, offers, nda, watchlist, messages, notifications, user, verify
src/components/    # home sections, shared layout, UI pieces
src/lib/           # auth options, Prisma client, validation schemas
```

## Getting started

Requirements: Node.js 20 or later.

```bash
git clone https://github.com/Memedem1n/DevExit.git
cd DevExit
npm install
```

Create a `.env` file:

```env
DATABASE_URL="file:./dev.db"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="replace-with-a-random-string"
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
```

Then create the database, load the sample data and start the dev server:

```bash
npx prisma db push
node prisma/seed.js
npm run dev
```

## Roadmap

Planned work is tracked in [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md): an AI valuation engine, data rooms, investor badges, input validation on every endpoint, rate limiting, tests, and a move from SQLite to PostgreSQL.

## Status

MVP. Payments, escrow and real revenue verification are not implemented yet.
