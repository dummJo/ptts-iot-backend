# PTTS IoT Backend

NestJS API for the PTTS IoT dashboard. It stores assets, telemetry, alarms, and configuration in PostgreSQL.

## Run locally

Install Node.js and PostgreSQL, create a database named `ptts_iot`, and set the connection variables shown in [`.env.example`](.env.example) in the process environment. The application reads `process.env`; copying the example file alone does not load it.

```bash
npm ci
npm run start:dev
```

The API listens on port `3001` by default. `CORS_ORIGIN` defaults to `http://localhost:3000`. Database connection defaults and entity configuration are in [`src/database.config.ts`](src/database.config.ts).

## API routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | Application response |
| GET | `/api/dashboard` | Dashboard telemetry |
| GET, POST | `/api/config` | Read or save configuration |
| GET | `/api/reports?period=<value>` | Report for `daily`, `weekly`, `monthly`, `3months`, `6months`, or `12months` |
| PATCH | `/api/alarms/:id/ack` | Acknowledge an alarm |
| GET, PUT | `/api/assets/:id` | Read or update an asset |

The controllers define the request and response contracts in `src/`. The alarm acknowledgment route currently attributes the action to `system`.

## Checks

```bash
npm run build
npm test
npm run test:e2e
```

The end-to-end test needs the database configured for the test process. `npm run lint` applies ESLint fixes, and `npm run format` rewrites files, so review the resulting diff before committing.

## Production notes

`npm run start:prod` runs `dist/main` after a build. TypeORM schema synchronization is enabled when `NODE_ENV` differs from `production`. Set production database credentials and `CORS_ORIGIN` through the deployment environment. The repository does not define a deployment target or release procedure.
