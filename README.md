# Nest.js Events Backend

A NestJS backend for managing events. Users can sign up, log in, organize events and respond to invitations. A small GraphQL school API is included alongside the REST API.

## Features

- **Events**: create, list, update and delete events; filter by date (today, tomorrow, this week, next week); paginated results with attendee counters (accepted / maybe / rejected).
- **Attendance**: respond to an event with accepted / maybe / rejected, list attendees of an event, list events organized by a user or attended by the current user.
- **Authentication**: registration, login with username and password, JWT-protected routes (tokens valid for 60 minutes), bcrypt password hashing.
- **Validation**: DTO validation with `class-validator`, including custom constraints (`UserDoesNotExist`, `IsRepeated`).
- **GraphQL**: code-first schema with Apollo, queries and mutations for users, login and a school domain (teachers, subjects and related entities).
- **Pagination**: a generic paginator shared by REST and GraphQL.
- **Dependency injection examples**: custom providers via `useClass`, `useValue` and `useFactory`.

## Tech stack

- NestJS 9, TypeScript
- TypeORM with MySQL
- Passport (local + JWT)
- GraphQL (`@nestjs/graphql`, Apollo)
- Jest and Supertest
- Docker Compose for local databases

## Project structure

```
src/
├── auth/           # users, profiles, JWT/local strategies, guards, resolvers
├── events/         # events, attendees, controllers, services, DTOs
├── school/         # GraphQL school domain
├── pagination/     # generic paginator
├── validation/     # custom validators
├── config/         # TypeORM configs (dev and prod)
├── app.module.ts
└── main.ts
test/
├── fixtures/       # SQL fixtures for e2e tests
├── utils.ts        # test helpers
└── *.e2e-spec.ts
```

## Getting started

### Prerequisites

- Node.js 16+ and npm
- Docker and Docker Compose

### Installation

```bash
npm install
```

### Database

Start the services:

```bash
docker-compose up -d
```

This starts MySQL (port 3306), Postgres (5432) and Adminer (8080).

Create the databases used by the app:

```sql
CREATE DATABASE `nest-events`;
CREATE DATABASE `nest-events-e2e`;
```

> The MySQL root password in `docker-compose.yml` is `example`, while `dev.env` and `e2e.env` use `root`. Make them match before starting the app.

### Environment

Configuration is read from `<NODE_ENV>.env` (`dev.env`, `e2e.env`):

| Variable         | Description                                   |
| ---------------- | --------------------------------------------- |
| `DB_HOST`        | Database host                                 |
| `DB_PORT`        | Database port                                 |
| `DB_USER`        | Database user                                 |
| `DB_PASSWORD`    | Database password                             |
| `DB_NAME`        | Database name                                 |
| `DB_DROP_SCHEMA` | `1` drops the schema on startup, `0` keeps it |
| `AUTH_SECRET`    | Secret used to sign JWT tokens                |

> Replace `AUTH_SECRET` with a strong secret outside local development.

### Run

```bash
# development (watch mode, uses dev.env)
npm run start:dev

# production build
npm run build
npm run start:prod
```

The server listens on `http://localhost:3000`. The GraphQL playground is available at `http://localhost:3000/graphql`.

## Scripts

| Command             | Description                      |
| ------------------- | -------------------------------- |
| `npm run start:dev` | Start in watch mode              |
| `npm run build`     | Compile to `dist/`               |
| `npm run lint`      | Lint and fix                     |
| `npm run format`    | Format with Prettier             |
| `npm test`          | Run unit tests                   |
| `npm run test:cov`  | Run unit tests with coverage     |
| `npm run test:e2e`  | Run e2e tests (needs a database) |

## REST API

Routes with `Auth: yes` require the header `Authorization: Bearer <token>`.

| Method | Route                               | Auth | Description                          |
| ------ | ----------------------------------- | ---- | ------------------------------------ |
| POST   | `/users`                            | no   | Register a user, returns a token     |
| POST   | `/auth/login`                       | no   | Log in, returns `userId` and `token` |
| GET    | `/auth/profile`                     | yes  | Current user profile                 |
| GET    | `/events`                           | no   | List events (`?when=&page=`)         |
| GET    | `/events/:id`                       | no   | Get an event with attendee counters  |
| POST   | `/events`                           | yes  | Create an event                      |
| PATCH  | `/events/:id`                       | yes  | Update an event (organizer only)     |
| DELETE | `/events/:id`                       | yes  | Delete an event (organizer only)     |
| GET    | `/events/:eventId/attendees`        | no   | List attendees of an event           |
| GET    | `/events-organized-by-user/:userId` | no   | Events organized by a user           |
| GET    | `/events-attendance`                | yes  | Events the current user attends      |
| GET    | `/events-attendance/:eventId`       | yes  | Current user's answer for an event   |
| PUT    | `/events-attendance/:eventId`       | yes  | Set current user's answer            |

The `when` filter accepts: `1` all, `2` today, `3` tomorrow, `4` this week, `5` next week.

### Example

```bash
# sign up
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "password": "password123",
    "retypedPassword": "password123",
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com"
  }'

# create an event
curl -X POST http://localhost:3000/events \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Team meetup",
    "description": "Monthly team meetup",
    "when": "2030-01-01T18:00:00.000Z",
    "address": "Main street 1"
  }'
```

## GraphQL API

Endpoint: `/graphql`. Operations include:

- `login(input)`: returns a token
- `userAdd(input)`: registers a user
- `me`: current user (requires `Authorization` header)
- `teachers`, `teacher(id)`: read teachers (paginated list and single item)
- `teacherAdd`, `teacherEdit`, `teacherDelete`: manage teachers

The schema is generated automatically from code (`autoSchemaFile`).

## Testing

```bash
# unit tests
npm test

# e2e tests (requires a running MySQL and the `nest-events-e2e` database)
npm run test:e2e
```

E2E tests load SQL fixtures from `test/fixtures` and reset the schema on every run (`DB_DROP_SCHEMA=1`).
