# Node.js clean architecture

A small Express API built in clean-architecture layers, kept as a reference for how I structure a TypeScript backend.

## Layout

- `src/entities/` domain entities (`BootCamp`)
- `src/services/` use cases (`bootcamps.service.ts`)
- `src/controllers/`, `src/routes/`, `src/dto/`, `src/middleware/` the HTTP edge, with `class-validator` DTOs
- `src/types/`, `src/utils/`, `src/helpers/` shared code
- TypeORM for persistence, `tsyringe` for dependency injection, Postgres or SQLite as the driver
- Jest for tests, husky and lint-staged on commit

The point of the layout is that a service talks to an entity and a repository, a controller talks to a service, and nothing above the repository layer knows about the database.

## Running it

```bash
npm install
npm run dev
```

```bash
npm test
```

Database settings live in `ormconfig.ts`, and the connection is read from the environment.

## Status

Reference project. The bootcamp entity and its service show the layering end to end; add a new domain by copying that pair.
