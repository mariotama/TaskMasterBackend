# TaskMaster API

REST API for **TaskMaster**, a gamified to-do app: completing tasks earns XP and coins, users level up, unlock achievements and spend coins on equipment that boosts their rewards.

Final project of my Web Application Development degree (DAW, 2025). The Angular client lives in **[TaskMasterFrontend](https://github.com/mariotama/TaskMasterFrontend)**.

![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Swagger](https://img.shields.io/badge/OpenAPI-Swagger-85EA2D?logo=swagger&logoColor=black)

## Features

- **Auth:** register and login with JWT (Passport), passwords hashed with bcrypt.
- **Tasks:** daily tasks and missions, full CRUD, completion history and stats. Daily tasks reset at midnight with scheduled jobs per time zone.
- **Progression:** XP and coins per completed task, multiple level-ups at once, bonuses from equipped items.
- **Economy:** wallet with transaction history and summary.
- **Shop:** equipment catalog by rarity (common, rare, epic), purchase, inventory, equip and unequip.
- **Achievements:** unlocked automatically, with stats.

## Architecture

```
src/
├── modules/        auth · user · task · wallet · shop · achievement
├── common/         progression and notification services, logging middleware,
│                   global exception filter, response interceptor, Swagger setup
└── shared/         enums and interfaces
```

- PostgreSQL with TypeORM entities.
- Configuration validated at startup with Joi: the app refuses to start with a missing variable.
- Global `ValidationPipe` with whitelisting, Helmet security headers and configurable CORS.
- Every endpoint is under `/api/v1` and documented with **Swagger/OpenAPI** at `/api/docs`.

## Run locally

Requirements: Node.js 20+ and a PostgreSQL database. The quickest way to get one is Docker:

```bash
docker run --name taskmaster-db -e POSTGRES_USER=taskmaster -e POSTGRES_PASSWORD=taskmaster -e POSTGRES_DB=taskmaster -p 5432:5432 -d postgres:16
```

Create a `.env` file at the root:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=taskmaster
DB_PASSWORD=taskmaster
DB_NAME=taskmaster
JWT_SECRET=change-me
JWT_EXPIRATION=1d
FRONTEND_URL=http://localhost:4200
```

Then:

```bash
npm install
npm run start:dev
```

The API runs at `http://localhost:3000/api/v1` and the docs at `http://localhost:3000/api/docs`.

## Tests

```bash
npm run test       # unit tests
npm run test:e2e   # end-to-end tests
```

## Status

The project was deployed on Railway for the degree presentation. The public demo is currently offline. Run it locally with the steps above.
