# ⏰ User Reminder API

A backend service for scheduling SMS reminders. Create users, schedule a text message for a specific date and time, and the service delivers it automatically through an SMS provider. Clients connected over WebSocket are notified in real time when a message is sent.

Built with **NestJS**, **PostgreSQL (TypeORM)**, **Socket.IO** and a cron-based scheduler.

---

## ✨ Features

- **User management** – create users and fetch them together with their scheduled messages
- **Scheduled messages** – schedule an SMS for any future date and time
- **Automatic delivery** – a background job checks for due messages every 10 seconds and sends them via SMS ([Melipayamak](https://www.melipayamak.com/))
- **Safe, duplicate-free sending** – each message is atomically claimed before sending, so it can never be sent twice, even if several instances of the app are running
- **Message lifecycle tracking** – every message has a status (`PENDING`, `PROCESSING`, `SENT`, `FAILED`, `CANCELLED`), a sent timestamp and a failure reason
- **Cancellation** – pending messages can be cancelled before they are sent
- **Real-time updates** – a Socket.IO gateway pushes a `messages:status-updated` event when a message is delivered
- **Input validation** – global `ValidationPipe` with whitelisting; unknown fields are rejected
- **Consistent error codes** – errors return a machine-readable `code` (e.g. `USER_NOT_FOUND`)
- **Docker ready** – multi-stage Dockerfile producing a small production image

---

## 🛠️ Tech Stack

| Technology                | Purpose                                         |
| ------------------------- | ----------------------------------------------- |
| **NestJS 11**             | Backend framework                               |
| **TypeScript**            | Typed language                                  |
| **PostgreSQL**            | Relational database                             |
| **TypeORM**               | ORM, entities and query builder                 |
| **@nestjs/schedule**      | Cron jobs for the delivery scheduler            |
| **Socket.IO** (WebSocket) | Real-time message status events                 |
| **Melipayamak**           | SMS provider                                    |
| **class-validator**       | DTO validation                                  |
| **Docker**                | Containerization (multi-stage build, Node 22)   |

---

## 🧠 How It Works

```
Client ──POST /messages──▶ API ──▶ PostgreSQL (status = PENDING)
                                        ▲
                                        │ every 10 seconds
                                  Scheduler (cron)
                                        │
          1. find PENDING messages where scheduledAt <= now
          2. atomically claim the message (PENDING → PROCESSING)
          3. send SMS through the provider
          4. mark as SENT (or FAILED with a reason)
          5. emit "messages:status-updated" over WebSocket
```

**Why the atomic claim matters:** the claim is a single conditional `UPDATE ... WHERE id = ? AND status = 'PENDING'`. Only one worker can change the row from `PENDING` to `PROCESSING`, so a message is never delivered twice, even when the scheduler runs on more than one instance.

**Message statuses**

| Status       | Meaning                                         |
| ------------ | ----------------------------------------------- |
| `PENDING`    | Waiting for its scheduled time                  |
| `PROCESSING` | Claimed by the scheduler and being sent         |
| `SENT`       | Delivered to the SMS provider successfully      |
| `FAILED`     | Sending failed (reason stored in `failureReason`) |
| `CANCELLED`  | Cancelled by the user before sending            |

---

## 📁 Project Structure

```
user-reminder-api/
├── src/
│   ├── users/                 # Users module (controller, service, entity, DTOs)
│   ├── messages/              # Messages module
│   │   ├── entities/          # Message entity and MessageStatus enum
│   │   ├── dto/               # Create/Update DTOs
│   │   ├── messages.service.ts    # Business logic and atomic claim/mark methods
│   │   ├── messages.scheduler.ts  # Cron job that delivers due messages
│   │   └── messages.gateway.ts    # Socket.IO gateway
│   ├── sms/                   # SMS provider integration (Melipayamak)
│   ├── database/              # Global TypeORM / PostgreSQL configuration
│   ├── app.module.ts
│   └── main.ts                # Bootstrap and global ValidationPipe
├── test/                      # e2e tests
├── Dockerfile                 # Multi-stage production build
├── .env.example
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 22 (the version used in the Dockerfile)
- **PostgreSQL** (local or hosted)
- An **SMS panel account** on Melipayamak (username, password, sender number)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/amir-hosein-003/user-reminder-api.git
cd user-reminder-api
```

2. **Install dependencies**

```bash
npm install
```

3. **Configure environment variables**

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

| Variable        | Description                                                              |
| --------------- | ------------------------------------------------------------------------ |
| `DATABASE_URL`  | PostgreSQL connection string, e.g. `postgresql://user:pass@localhost:5432/reminders` |
| `DB_SYNC`       | Set to `true` to let TypeORM create/update tables automatically (**development only**) |
| `SMS_USERNAME`  | SMS panel username                                                       |
| `SMS_PASSWORD`  | SMS panel password                                                       |
| `SMS_FROM`      | SMS panel sender number                                                  |
| `PORT`          | Optional. Defaults to `3000`                                             |

> ⚠️ Keep `DB_SYNC=false` in production and use migrations instead.

4. **Run the application**

```bash
# Development (watch mode)
npm run start:dev

# Production
npm run build
npm run start:prod
```

The API is available at `http://localhost:3000`.

### 🐳 Run with Docker

```bash
docker build -t user-reminder-api .
docker run -p 3000:3000 --env-file .env user-reminder-api
```

> `.env` files are excluded from the image by `.dockerignore`, so pass the variables at runtime. If PostgreSQL runs on your host machine, use `host.docker.internal` instead of `localhost` in `DATABASE_URL`.

---

## 📚 API Reference

### Users

| Method | Endpoint     | Description                                       |
| ------ | ------------ | ------------------------------------------------- |
| `POST` | `/users`     | Create a user                                     |
| `GET`  | `/users`     | List all users with their messages                |
| `GET`  | `/users/:id` | Get one user with their messages                  |

**Create a user**

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Ali",
    "lastName": "Ahmadi",
    "birthDate": "1998-05-20",
    "phone": "09123456789",
    "email": "ali@example.com"
  }'
```

### Messages

| Method   | Endpoint        | Description                                                            |
| -------- | --------------- | ---------------------------------------------------------------------- |
| `POST`   | `/messages`     | Schedule a new message                                                 |
| `GET`    | `/messages`     | List all messages ordered by scheduled time (includes the user)        |
| `GET`    | `/messages/:id` | List the messages of a user (`:id` is the **user ID**)                 |
| `DELETE` | `/messages/:id` | Cancel a message (`:id` is the **message ID**, only while `PENDING`)   |

**Schedule a message**

```bash
curl -X POST http://localhost:3000/messages \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "b3c2e6a0-1d4f-4c1a-9f7e-2a5d8c9e0f11",
    "message": "Reminder: your appointment is tomorrow at 10:00",
    "scheduledAt": "2030-01-15T09:00:00.000Z"
  }'
```

Rules:

- `userId` must be a valid UUID of an existing user
- `message` must be 1–1000 characters
- `scheduledAt` must be a valid ISO 8601 date **in the future**

**Example response**

```json
{
  "id": "0f6c1a52-8d0e-4b5a-9c58-6d2e4f1b7a33",
  "message": "Reminder: your appointment is tomorrow at 10:00",
  "scheduledAt": "2030-01-15T09:00:00.000Z",
  "status": "PENDING",
  "sentAt": null,
  "failureReason": null,
  "createdAt": "2030-01-14T12:00:00.000Z",
  "updatedAt": "2030-01-14T12:00:00.000Z"
}
```

---

## 🔌 WebSocket Events

The server exposes a Socket.IO gateway on the same port as the HTTP server.

| Event                      | Direction        | Payload                                  | Description                             |
| -------------------------- | ---------------- | ---------------------------------------- | --------------------------------------- |
| `connection:success`       | server → client  | `{ message }`                            | Sent right after a client connects      |
| `messages:status-updated`  | server → client  | `{ messageId, status }`                  | Sent when a message has been delivered  |

**Client example**

```js
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000');

socket.on('messages:status-updated', ({ messageId, status }) => {
  console.log(`Message ${messageId} is now ${status}`);
});
```

---

## ❗ Error Format

Errors return the standard NestJS response with a machine-readable `code`:

```json
{
  "code": "USER_NOT_FOUND",
  "statusCode": 404,
  "message": "Not Found"
}
```

| Code                         | HTTP | When                                                  |
| ---------------------------- | ---- | ----------------------------------------------------- |
| `USER_ALREADY_EXIST`         | 400  | A user with the same phone number already exists      |
| `USER_NOT_FOUND`             | 404  | The user does not exist                               |
| `INVALID_DATE`               | 400  | `scheduledAt` is invalid or not in the future         |
| `MESSAGE_NOT_FOUND`          | 404  | The message does not exist                            |
| `MESSAGE_CANNOT_BE_CANCELLED`| 400  | Only `PENDING` messages can be cancelled              |
| `SMS_SERVICE_UNAVAILABLE`    | 503  | The SMS provider rejected the request or is unreachable |

Validation errors (wrong types, unknown fields, etc.) return `400` with the list of problems.

---

## 🗄️ Data Model

### User

| Field       | Type                    | Notes            |
| ----------- | ----------------------- | ---------------- |
| `id`        | `uuid`                  | Primary key      |
| `firstName` | `varchar(100)`          |                  |
| `lastName`  | `varchar(100)`          |                  |
| `birthDate` | `date`                  |                  |
| `phone`     | `varchar(20)`           | Unique           |
| `email`     | `varchar(254)`          | Unique           |
| `createdAt` / `updatedAt` | `timestamptz` |                |

### Message

| Field           | Type           | Notes                                              |
| --------------- | -------------- | -------------------------------------------------- |
| `id`            | `uuid`         | Primary key                                        |
| `user`          | relation       | Many-to-one to `User` (`RESTRICT` on delete)       |
| `message`       | `text`         |                                                    |
| `scheduledAt`   | `timestamptz`  | When the message should be sent                    |
| `status`        | `enum`         | Defaults to `PENDING`                              |
| `sentAt`        | `timestamptz`  | Nullable                                           |
| `failureReason` | `text`         | Nullable                                           |
| `createdAt` / `updatedAt` | `timestamptz` |                                          |

A composite index on `(status, scheduledAt)` keeps the scheduler's "find due messages" query fast.

---

## 🧪 Running Tests

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Coverage
npm run test:cov
```

---

## 🚧 Roadmap

- [ ] Update and delete endpoints for users
- [ ] Authentication (JWT) and authorization for the API and WebSocket gateway
- [ ] Emit a WebSocket event when a message fails, not only when it is sent
- [ ] Send events only to the owner of a message (rooms) instead of broadcasting
- [ ] Replace cron polling with delayed jobs using **BullMQ + Redis**, including automatic retries
- [ ] Database migrations instead of `synchronize`
- [ ] `docker-compose` setup with PostgreSQL
- [ ] Swagger API documentation
- [ ] Unit and e2e tests for the scheduler and services

---

## 👤 Author

**Amir Hosein Kanani**

- GitHub: [@amir-hosein-003](https://github.com/amir-hosein-003)
