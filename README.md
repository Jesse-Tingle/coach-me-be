# Coach Me | REST API

A full-stack coaching platform designed to help coaches manage
client relationships, organize coaching sessions, and track
individual goals and progress.

This repository contains the backend API, developed collaboratively
as part of Lambda School Labs (now BloomTech).

[Frontend Repository](https://github.com/Jesse-Tingle/coach-me-fe) ·
[Original Backend Repository](https://github.com/BloomTech-Labs/coach-me-be) ·
[Contributors](https://github.com/BloomTech-Labs/coach-me-be/graphs/contributors)

---

## Overview

Coach Me brings client management, goal tracking, and coaching
sessions into a single platform.

The backend provides a RESTful API built with Node.js and Express,
using PostgreSQL for relational data storage and Knex.js for
database queries, migrations, and seed management.

The project provided experience working within a collaborative
software development environment, coordinating frontend and backend
development, and implementing features across multiple application
layers.

## My Contributions

As a full-stack developer on the Coach Me team, I contributed
to API development, database modeling, and frontend functionality.

### Backend Development

- Implemented REST API endpoints for creating, retrieving,
  updating, and deleting client goals.
- Developed client search functionality using URL query parameters.
- Created database tables and seed data for client conditions.
- Addressed issues with coach endpoints and development seed data.
- Collaborated with other developers through feature branches
  and Git-based workflows.

### Frontend Development

- Developed client search form functionality.
- Implemented client list rendering.
- Refined dashboard layouts and component styling.
- Updated interface designs based on UX feedback.

### Selected Contributions

| Contribution | Source |
|---|---|
| Client goal management endpoints | [View commit](https://github.com/Jesse-Tingle/coach-me-be/commit/abafda60dc534afaeb54d3197d27f6e99e72f186) |
| Client search functionality | [View commit](https://github.com/Jesse-Tingle/coach-me-be/commit/8038024fb0f236aef5e03f5b1af9fcd334c02334) |
| Client condition tables and seed data | [View commit](https://github.com/Jesse-Tingle/coach-me-be/commit/0948b9cf6c602799abeb69e650af57a11fc642ca) |

[View my backend commit history](https://github.com/Jesse-Tingle/coach-me-be/commits/master/?author=Jesse-Tingle)

---

## Features

### Coach Management

- Coach profile management
- Client list management
- Client search and filtering
- Coaching session management

### Client Management

- Client profiles
- Client condition records
- Individual goal tracking
- Coaching session history

### Authentication

- User authentication
- Password hashing
- Session management
- Third-party authentication integrations

### Database Management

- Relational database modeling
- Database migrations
- Development seed data
- SQL query building with Knex.js

---

## Technology Stack

| Category | Technologies |
|---|---|
| Language | JavaScript |
| Runtime | Node.js |
| Framework | Express.js |
| Database | PostgreSQL |
| Query Builder | Knex.js |
| Authentication | Passport.js, JWT, bcrypt, Express Session |
| Validation | Express Validator |
| Testing | Jest, Chai, Chai HTTP |
| Development Tools | Nodemon, dotenv, Git, GitHub |
| Additional Integrations | AWS SDK, SendGrid, Twilio |

---

## Application Architecture

The backend separates HTTP routing, middleware, database
operations, and application configuration into distinct modules.

```mermaid
flowchart TD
    A[React Frontend] --> B[Express REST API]
    B --> C[Middleware]
    C --> D[Authentication Routes]
    C --> E[Coach Routes]
    C --> F[Client Routes]
    C --> G[Media Routes]
    D --> H[Data Models]
    E --> H
    F --> H
    H --> I[Knex.js]
    I --> J[(PostgreSQL)]
```

This diagram provides a simplified overview of the application's
request flow and database architecture.

## Project Structure

```text
coach-me-be/
├── .github/
│   └── workflows/
├── config/
├── data/
│   ├── migrations/
│   └── seeds/
├── middleware/
├── models/
├── public/
├── routes/
│   ├── auth/
│   ├── chat/
│   ├── client/
│   ├── coach/
│   ├── media/
│   └── router-index.js
├── tests/
│   └── auth/
├── .env.example
├── index.js
├── knexfile.js
├── package.json
└── server.js
```

---

## Getting Started

### Prerequisites

- Node.js
- npm
- PostgreSQL
- Git

This application was originally developed in 2020 and uses
legacy dependencies. Compatibility with current runtime and
dependency versions has not been verified.

### 1. Clone the repository

```bash
git clone https://github.com/Jesse-Tingle/coach-me-be.git
cd coach-me-be
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file using the provided example.

```bash
cp .env.example .env
```

Configure the required application and database variables.

| Variable | Description |
|---|---|
| NODE_ENV | Application environment |
| PORT | Server port |
| DB_NAME | PostgreSQL database name |
| DB_USER | PostgreSQL username |
| DB_PASSWORD | PostgreSQL password |
| DB_SERVER | Database host |
| DB_PORT | Database port |
| JWT_SECRET | Token signing secret |
| SESSION_SECRET | Session signing secret |
| CLIENT_URL | Frontend application URL |

Additional configuration may be required for third-party
authentication, email, messaging, and other integrations.

Refer to [.env.example](./.env.example) for the available
configuration variables.

Keep local credentials and environment files out of version control.

### 4. Initialize the database

Create a dedicated local PostgreSQL database and configure its
connection details in the environment file.

Run the database migrations.

```bash
npm run migrate
```

Populate the development database with seed data if needed.

```bash
npm run seed
```

### 5. Start the development server

```bash
npm run dev
```

The default server address is:

```text
http://localhost:5000
```

The API base URL is:

```text
http://localhost:5000/api
```

---

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the application |
| `npm run dev` | Start the development server with Nodemon |
| `npm run migrate` | Apply database migrations |
| `npm run rollback` | Roll back the latest migration batch |
| `npm run seed` | Populate database seed data |
| `npm test` | Run the Jest test suite |
| `npm run coverage` | Generate a test coverage report |

---

## API Documentation

The following tables highlight selected endpoints implemented
in the backend.

### Route Groups

| Base Route | Purpose |
|---|---|
| `/api/auth` | Authentication |
| `/api/coach` | Coach management |
| `/api/client` | Client management |
| `/api/media` | Media management |

### Coach Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/coach` | Retrieve coaches |
| GET | `/api/coach/:id` | Retrieve a coach |
| PUT | `/api/coach/:id` | Update a coach |
| DELETE | `/api/coach/:id` | Delete a coach |
| GET | `/api/coach/:id/clients` | Retrieve a coach's clients |
| GET | `/api/coach/:id/sessions` | Retrieve coaching sessions |

### Client Goal Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/coach/:id/clients/:clientID/goals` | Retrieve client goals |
| GET | `/api/coach/:id/clients/:clientID/goals/:goalID` | Retrieve a specific goal |
| POST | `/api/coach/:id/clients/:clientID/goals` | Create a goal |
| PUT | `/api/coach/:id/clients/:clientID/goals/:goalID` | Update a goal |
| DELETE | `/api/coach/:id/clients/:clientID/goals/:goalID` | Delete a goal |

### Client Search

The client search endpoint supports first and last name
query parameters.

```http
GET /api/coach/:id/client_list/search
```

Example request using fictional data:

```http
GET /api/coach/1/client_list/search?first_name=Alex&last_name=Smith
```

### Additional API Resources

- [Authentication Routes](./routes/auth/auth.js)
- [Coach Routes](./routes/coach/coach.js)
- [Client Routes](./routes/client/client.js)
- [Media Routes](./routes/media/media-route.js)
- [Route Configuration](./routes/router-index.js)

---

## Database

Coach Me uses PostgreSQL as its relational database and Knex.js
to manage database interactions.

Database development included:

- Relational schema design
- Table relationships
- Migration management
- Development seed data
- Query construction
- Data retrieval and filtering

### Database Resources

- [Database Configuration](./knexfile.js)
- [Migrations](./data/migrations)
- [Seed Data](./data/seeds)
- [Data Models](./models)

---

## Testing

The project includes Jest-based testing infrastructure and
authentication tests covering required login fields for
coaches and clients.

Run the test suite with:

```bash
npm test
```

Generate a coverage report with:

```bash
npm run coverage
```

Use a dedicated test database when running database-dependent
tests. The existing test and development configurations reference
the same environment variable names for database connections.

[Test Directory](./tests)

---

## Engineering Experience

Working on Coach Me provided practical experience with:

- Collaborative full-stack development
- RESTful API design
- Relational database modeling
- Backend and frontend integration
- Database migrations and seeding
- Debugging across application layers
- Translating UX feedback into interface improvements
- Feature branching and version control

---

## Project Status

Coach Me is a historical collaborative educational project
originally developed through Lambda School Labs.

This fork is maintained as a portfolio reference documenting
my contributions and experience working on a development team.

The application uses legacy dependencies and would require
dependency updates, configuration review, additional testing,
and security improvements before production use.

Current deployment availability and test results have not
been verified.

---

## Team and Attribution

Coach Me was developed collaboratively by students participating
in Lambda School Labs, now known as BloomTech.

This repository is a personal fork of the original team's backend
repository. The application represents the combined work of
multiple contributors.

- [Original Backend Repository](https://github.com/BloomTech-Labs/coach-me-be)
- [Original Backend Contributors](https://github.com/BloomTech-Labs/coach-me-be/graphs/contributors)
- [Frontend Repository](https://github.com/Jesse-Tingle/coach-me-fe)
- [Code of Conduct](./code_of_conduct.md)

## License

This project is distributed under the [MIT License](./LICENSE).
