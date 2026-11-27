# HireATech — Project Skeleton

Scaffold only. No application code, routes, components, or database tables exist yet.

## Folder tree

```
hire-a-tech/
├── client/                      React + TypeScript (Vite)
│   ├── src/
│   │   ├── index.css            Tailwind entry (one import line)
│   │   └── main.tsx             empty React entry point
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   ├── tsconfig.app.json
│   ├── tsconfig.node.json
│   ├── vite.config.ts           React + Tailwind plugins
│   └── .oxlintrc.json
├── server/                      Express + TypeScript
│   ├── src/
│   │   ├── routes/              (empty, .gitkeep)
│   │   ├── controllers/         (empty, .gitkeep)
│   │   ├── middleware/          (empty, .gitkeep)
│   │   ├── db/                  (empty, .gitkeep)
│   │   └── utils/               (empty, .gitkeep)
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   └── tsconfig.json
├── database/
│   ├── migrations/              (empty, .gitkeep)
│   ├── seeds/                   (empty, .gitkeep)
│   └── .env.example
├── .gitignore
├── PRODUCT.md
├── TECHNICAL.md
└── SPEC.md
```

The server entry point (`server/src/index.ts`) is intentionally not created: this phase is scaffold only. `npm run dev` and `npm run build` start working as soon as that file exists.

## Installed dependencies

### client/

| Package | Type | Reason |
|---|---|---|
| react | dependency | UI runtime. |
| react-dom | dependency | Renders React into the browser DOM. |
| react-router-dom | dependency | Client-side routing (installed, not used yet). |
| tailwindcss | devDependency | Utility CSS framework. |
| @tailwindcss/vite | devDependency | Tailwind v4 integration for Vite. |
| vite | devDependency | Dev server and production bundler. |
| @vitejs/plugin-react | devDependency | JSX transform and Fast Refresh. |
| typescript | devDependency | Type checking and compiling. |
| @types/react | devDependency | React type definitions. |
| @types/react-dom | devDependency | React DOM type definitions. |
| @types/node | devDependency | Node types used by the Vite config. |
| oxlint | devDependency | Fast linter shipped with the Vite template. |

### server/

| Package | Type | Reason |
|---|---|---|
| express | dependency | HTTP server and routing. |
| pg | dependency | PostgreSQL driver for plain parameterized SQL (no ORM). |
| argon2 | dependency | Password and OTP hashing. |
| express-session | dependency | Cookie-based sessions. |
| helmet | dependency | Security response headers. |
| cors | dependency | Restricts cross-origin access to the client origin. |
| dotenv | dependency | Loads environment variables from `.env`. |
| nodemailer | dependency | Sends login and password-reset OTP emails. |
| node-cron | dependency | Scheduled background jobs (booking expiry). |
| typescript | devDependency | Type checking and compiling. |
| tsx | devDependency | Runs TypeScript directly and watches files. |
| @types/node | devDependency | Node type definitions. |
| @types/express | devDependency | Express type definitions. |
| @types/pg | devDependency | pg type definitions. |
| @types/express-session | devDependency | express-session type definitions. |
| @types/cors | devDependency | cors type definitions. |
| @types/nodemailer | devDependency | nodemailer type definitions. |

No ORM, SQL builder, or other runtime dependency is installed.

## How to run

### Client

```bash
cd client
npm install
npm run dev          # http://localhost:5173
```

Other scripts: `npm run build` (type check + production build), `npm run preview`, `npm run lint`.

### Server

```bash
cd server
npm install
cp .env.example .env    # then fill in real values
npm run dev             # tsx watch src/index.ts
```

Other scripts: `npm run build` (tsc → `dist/`), `npm start` (node `dist/index.js`). Both need `src/index.ts` to exist.

### Database

No SQL has been created or run. When migrations are added, point `psql` at the database using `database/.env.example` and run the `.sql` files in order:

```bash
psql -h localhost -U postgres -d hireatech -f database/migrations/001_....sql
```

## Required environment variables

### server/.env

| Variable | Purpose | Example |
|---|---|---|
| NODE_ENV | Runtime mode | `development` |
| PORT | Express port | `5000` |
| DATABASE_URL | PostgreSQL connection string used by `pg` | `postgresql://postgres:change-me@localhost:5432/hireatech` |
| SESSION_SECRET | Signs the session cookie | long random string |
| CORS_ORIGIN | Allowed client origin | `http://localhost:5173` |
| SMTP_HOST | SMTP server | `smtp.gmail.com` |
| SMTP_PORT | SMTP port | `587` |
| SMTP_USER | SMTP login | `your.email@gmail.com` |
| SMTP_PASS | Gmail app password | `your-google-app-password` |
| MAIL_FROM | From address on OTP emails | `"HireATech <your.email@gmail.com>"` |
| PRINT_CODES_TO_CONSOLE | Demo aid: print OTPs in the server console | `true` |

### database/.env

| Variable | Purpose | Example |
|---|---|---|
| PGHOST | PostgreSQL host | `localhost` |
| PGPORT | PostgreSQL port | `5432` |
| PGDATABASE | Database name | `hireatech` |
| PGUSER | Database user | `postgres` |
| PGPASSWORD | Database password | `change-me` |
