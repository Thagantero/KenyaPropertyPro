# Kenya Property Pro

A full-stack property discovery and management website for Kenya's real-estate market. Public visitors browse listings while administrators maintain the property catalogue.

## Key capabilities

- County-aware property discovery and filters.
- Property detail pages, galleries and enquiries.
- Blog and contact pages.
- Administrative listing management.

## Technology

React · TypeScript · Vite · Wouter · Express · Drizzle ORM · Tailwind CSS · TanStack Query · Radix UI / shadcn-style components · PostgreSQL

## Repository layout

- `client/src/` — React interface.
- `server/` — Express API and persistence.
- `shared/schema.ts` — shared data models.
- `replit.md` — additional architecture notes.

## Local development

Use a current Node.js version supported by the project and npm. From the repository root:

```sh
git clone https://github.com/Thagantero/KenyaPropertyPro.git
cd KenyaPropertyPro
npm ci
npm run dev
```

Open the local address printed by the development server.

Set `DATABASE_URL` before starting the server. For a new development database only, review `shared/schema.ts` and run `npm run db:push` to provision the schema.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run build` | Create the production build |
| `npm run start` | Start the configured production server |
| `npm run check` | Check TypeScript types |

## Operational notes

Requires a PostgreSQL database configured with DATABASE_URL. Review migrations and admin authorization before deployment.
