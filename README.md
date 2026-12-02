# EventHive Server

EventHive ekta modular RESTful backend API, jeta event management ar ticket booking er jonno banano hoyeche. Ei project ta **Node.js**, **TypeScript (`strict: true`)**, **Express 5**, ar **PostgreSQL** (`pg.Pool` with raw parameterized SQL queries) diye build kora hoyeche.

---

## Overview & Core Features

- **Authentication & Role-Based Access Control (`attendee`, `organizer`):**
  - User registration e `bcrypt` password hashing (`10` salt rounds) ar JWT-based authentication (`{ id, role }`) use kora hoyeche.
  - Role enforcement (`organizer` chara keu event create/manage korte parbe na) ar strict resource ownership check (`404` existence check age, tarpor `403` ownership check).
- **Public Event Browsing & Search:**
  - Sob events publicly visible (`created_at DESC` onujayi newest first) ar `title` ba `description` er upor case-insensitive partial search (`ILIKE`) kora jay.
  - Single event details e nested `organizer` (`{ id, name, email }`) object attach kora thake.
- **Seat Inventory & Transaction Safety:**
  - Event create korle `available_seats` automatic `total_seats` er soman hoye jay, ar `total_seats` update korle `new_total_seats - sold` hisab kore recalculate hoy.
  - Event e `confirmed` booking thakle event delete kora jabe na; ar `cancelled` booking thakle event delete er sathe cascade delete hoye jabe.
  - Ticket booking ar cancel korar somoy atomic PostgreSQL transaction (`BEGIN` / `FOR UPDATE` / `COMMIT` / `ROLLBACK`) use kora hoyeche, jate race condition na hoy ar cancel korle seats automatic restore hoy.
- **Centralized Error Handling:**
  - Custom `AppError` ar Express 5 global error middleware diye consistent JSON response dewa hoy — kono stack trace ba raw SQL error leak kora hoy na.

---

## Live Deployment & Links (Demo Placeholders)

> **Note:** Niche live URL ar interview video er jaygay demo link dewa ache — deploy ar video upload sesh hole nijer original link diye update kore niben.

- **Live API Base URL:** `https://demo-eventhive-server.vercel.app` *(Demo - pore update korte hobe)*
- **Health Check Endpoint:** `https://demo-eventhive-server.vercel.app/health` *(Demo - pore update korte hobe)*
- **GitHub Repository:** [https://github.com/khalid66527/B4-A2-Eventhive](https://github.com/khalid66527/B4-A2-Eventhive)
- **Technical Interview Video:** `https://drive.google.com/file/d/YOUR_VIDEO_ID_HERE/view?usp=sharing` *(Demo - nijer video link dite hobe)*

---

## Tech Stack & Architecture

| Layer / Tool | Choice |
| --- | --- |
| **Runtime** | Node.js (LTS 22.x / 24.x) |
| **Language** | TypeScript (`strict: true`) |
| **Framework** | Express `5.x` |
| **Database** | PostgreSQL via native `pg` (`Pool`) — kono ORM nai |
| **SQL Safety** | Raw parameterized queries (`$1, $2, ...`) sob query te |
| **Password Hashing** | `bcrypt` (10 salt rounds) |
| **Auth Tokens** | `jsonwebtoken` (JWT) |
| **Validation** | `zod` request validation |
| **Architecture** | Feature-based modular layered design (`route → controller → service` + `validation`) |
| **Deployment** | Vercel (`@vercel/node`) |

---

## Database Schema Summary

Server start hole ba serverless cold start e tables missing thakle `initDatabase()` function automatic tables create kore nibe (`CREATE TABLE IF NOT EXISTS`).

### 1. `users`
| Column | Constraints | Notes |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | Auto-increment user ID |
| `name` | `VARCHAR(150) NOT NULL` | User er full name |
| `email` | `VARCHAR(255) NOT NULL UNIQUE` | Lowercased unique login email |
| `password` | `TEXT NOT NULL` | `bcrypt` hashed password (response e kokhono return kora hoy na) |
| `role` | `VARCHAR(20) NOT NULL DEFAULT 'attendee' CHECK (role IN ('attendee', 'organizer'))` | Access control role |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Auto creation timestamp |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Auto update timestamp |

### 2. `events`
| Column | Constraints | Notes |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | Auto-increment event ID |
| `title` | `VARCHAR(200) NOT NULL` | Event er title |
| `description` | `TEXT NOT NULL` | Event er detailed description |
| `category` | `VARCHAR(100) NOT NULL` | Category tag (e.g., `tech`, `music`, `workshop`) |
| `date` | `TIMESTAMPTZ NOT NULL` | Scheduled date & time |
| `location` | `VARCHAR(255) NOT NULL` | Venue ba online link |
| `total_seats` | `INTEGER NOT NULL CHECK (total_seats > 0)` | Maximum ticket capacity |
| `available_seats` | `INTEGER NOT NULL CHECK (available_seats >= 0)` | Current available seats (`chk_available_le_total: available_seats <= total_seats`) |
| `price` | `NUMERIC(10, 2) NOT NULL CHECK (price >= 0)` | Per ticket price |
| `organizer_id` | `INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE` | Creator user ID |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Auto creation timestamp |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Update ba seat change hole refresh hoy |

### 3. `bookings`
| Column | Constraints | Notes |
| --- | --- | --- |
| `id` | `SERIAL PRIMARY KEY` | Auto-increment booking ID |
| `event_id` | `INTEGER NOT NULL REFERENCES events(id) ON DELETE CASCADE` | Linked event (`cancelled` bookings event delete er sathe cascade delete hoy) |
| `attendee_id` | `INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE` | Booking owner user ID |
| `tickets_booked` | `INTEGER NOT NULL CHECK (tickets_booked > 0)` | Koyta seat book kora hoyeche |
| `total_price` | `NUMERIC(10, 2) NOT NULL CHECK (total_price >= 0)` | `tickets_booked * event.price` hisabe calculate hoy |
| `status` | `VARCHAR(20) NOT NULL DEFAULT 'confirmed' CHECK (status IN ('confirmed', 'cancelled'))` | Booking state |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Auto creation timestamp |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Cancel korle update hoy |

---

## Local Setup & Environment Variables

### 1. Clone & Install
```bash
git clone https://github.com/khalid66527/B4-A2-Eventhive.git
cd B4-A2-Eventhive
npm install
```

### 2. Environment Variables Configure Kora
Project root e ekta `.env` file create korte hobe (reference er jonno [.env.example](./.env.example) dekhun):

```env
PORT=5000
DATABASE_URL=postgresql://username:password@localhost:5432/eventhive
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=7d
```

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | Optional (default `5000`) | Local HTTP server port (`1–65535`) |
| `DATABASE_URL` | Required | PostgreSQL connection string (`postgres://` ba `postgresql://`) |
| `JWT_SECRET` | Required | JWT sign ar verify korar secret key |
| `JWT_EXPIRES_IN` | Optional (default `7d`) | JWT expiration time (e.g., `7d`, `24h`) |

### 3. Run Locally & Build
```bash
# Development mode (tsx diye hot reload)
npm run dev

# Type-check & TypeScript compile kore dist/ e neya
npm run build

# Compiled production build run kora
npm start
```

---

## Authentication & Error Handling Rules

- **JWT Payload:** `{ "id": <user_id>, "role": "attendee" | "organizer" }`
- **Authorization Header:** Sob protected endpoint dui format e token accept kore:
  - `Authorization: Bearer <JWT_TOKEN>`
  - `Authorization: <JWT_TOKEN>`
- **`:id` Endpoints e Check Order:** Prothome resource ache kina check kora hoy (`404 Not Found`), tarpor ownership/permission check kora hoy (`403 Forbidden`).

### Response Formats

**Success Response:**
```json
{
  "success": true,
  "message": "Operation description",
  "data": {}
}
```

**Validation Error Response:**
```json
{
  "success": false,
  "message": "Validation Error",
  "errors": [
    {
      "field": "tickets_booked",
      "message": "Tickets booked must be greater than 0"
    }
  ]
}
```

**Business / Auth Error Response:**
```json
{
  "success": false,
  "message": "Insufficient available seats for this event"
}
```

### HTTP Status Codes

| Code | Meaning |
| --- | --- |
| `200` | Successful `GET`, `PATCH`, ba `DELETE` request |
| `201` | Successful `POST` resource creation |
| `400` | Validation error, invalid ID/input, past event date, seat kom thaka, `total_seats` sold tickets er cheye kom dewa, ba confirmed booking thakle event delete korar chesta |
| `401` | Missing, malformed, expired, ba invalid JWT token, athoba invalid login credentials |
| `403` | Valid token kintu role permission nai, organizer nijer event book korar chesta korle, ba onno user er resource modify korle |
| `404` | Event ba booking khuje na pele |
| `409` | Signup e duplicate email ba already cancelled booking abar cancel korar chesta |
| `500` | Unexpected server ba database error (stack trace ar raw SQL error kokhono dekhano hoy na) |

---

## API Endpoints Documentation

Base URL (Demo Production): `https://demo-eventhive-server.vercel.app`  
Base URL (Local): `http://localhost:5000`

> Utility endpoints: `GET /` root health response dey (`200`), ar `GET /health` PostgreSQL connection verify kore (`200` / `503`).

---

### Authentication Module

#### 1. User Registration
- **Endpoint:** `POST /api/v1/auth/signup`
- **Access:** Public
- **Request Body:** (`role` optional, na dile default `attendee` hoy; sudhu `attendee` ba `organizer` allowed)
```json
{
  "name": "Sarah Connor",
  "email": "sarah@eventhive.com",
  "password": "securePassword123",
  "role": "organizer"
}
```
- **Success Response (`201 Created`):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": 1,
    "name": "Sarah Connor",
    "email": "sarah@eventhive.com",
    "role": "organizer",
    "created_at": "2026-11-15T09:00:00.000Z",
    "updated_at": "2026-11-15T09:00:00.000Z"
  }
}
```
- **Error Cases:** `400` Validation failure · `409` Email already registered

---

#### 2. User Login
- **Endpoint:** `POST /api/v1/auth/login`
- **Access:** Public
- **Request Body:**
```json
{
  "email": "sarah@eventhive.com",
  "password": "securePassword123"
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "name": "Sarah Connor",
      "email": "sarah@eventhive.com",
      "role": "organizer"
    }
  }
}
```
- **Error Cases:** `400` Validation failure · `401` Invalid email or password (wrong email ar wrong password duitar jonnoi same message)

---

### Events Module

#### 3. Create Event
- **Endpoint:** `POST /api/v1/events`
- **Access:** Protected (`organizer` role only)
- **Headers:** `Authorization: Bearer <JWT_TOKEN>` (or `Authorization: <JWT_TOKEN>`)
- **Request Body:** (`organizer_id` token er `req.user.id` theke neya hoy, ar `available_seats` shurute `total_seats` er soman set hoy)
```json
{
  "title": "TypeScript Advanced Architecture",
  "description": "Deep dive into enterprise TS patterns and modular design.",
  "category": "tech",
  "date": "2026-12-10T10:00:00.000Z",
  "location": "Dhaka Tech Hub",
  "total_seats": 50,
  "price": 1500.00
}
```
- **Success Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Event created successfully",
  "data": {
    "id": 1,
    "title": "TypeScript Advanced Architecture",
    "description": "Deep dive into enterprise TS patterns and modular design.",
    "category": "tech",
    "date": "2026-12-10T10:00:00.000Z",
    "location": "Dhaka Tech Hub",
    "total_seats": 50,
    "available_seats": 50,
    "price": "1500.00",
    "organizer_id": 1,
    "created_at": "2026-11-15T10:30:00.000Z",
    "updated_at": "2026-11-15T10:30:00.000Z"
  }
}
```
- **Error Cases:** `400` Validation failure · `401` Unauthorized · `403` Forbidden (organizer na hole)

---

#### 4. Get All Events
- **Endpoint:** `GET /api/v1/events` (optional query: `GET /api/v1/events?search=TypeScript`)
- **Access:** Public
- **Query Parameters:**
  - `search` *(optional)*: `title` ba `description` e case-insensitive partial match (`ILIKE`). `search` na dile sob events `created_at DESC` order e return kore.
- **Success Response (`200 OK`):** (konoi event na mille `data: []`)
```json
{
  "success": true,
  "message": "Events retrieved successfully",
  "data": [
    {
      "id": 1,
      "title": "TypeScript Advanced Architecture",
      "description": "Deep dive into enterprise TS patterns and modular design.",
      "category": "tech",
      "date": "2026-12-10T10:00:00.000Z",
      "location": "Dhaka Tech Hub",
      "total_seats": 50,
      "available_seats": 50,
      "price": "1500.00",
      "organizer_id": 1,
      "created_at": "2026-11-15T10:30:00.000Z",
      "updated_at": "2026-11-15T10:30:00.000Z"
    }
  ]
}
```

---

#### 5. Get Single Event by ID
- **Endpoint:** `GET /api/v1/events/:id`
- **Access:** Public
- **Path Parameter:** `id` (positive integer)
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Event retrieved successfully",
  "data": {
    "id": 1,
    "title": "TypeScript Advanced Architecture",
    "description": "Deep dive into enterprise TS patterns and modular design.",
    "category": "tech",
    "date": "2026-12-10T10:00:00.000Z",
    "location": "Dhaka Tech Hub",
    "total_seats": 50,
    "available_seats": 50,
    "price": "1500.00",
    "organizer_id": 1,
    "created_at": "2026-11-15T10:30:00.000Z",
    "updated_at": "2026-11-15T10:30:00.000Z",
    "organizer": {
      "id": 1,
      "name": "Sarah Connor",
      "email": "sarah@eventhive.com"
    }
  }
}
```
- **Error Cases:** `400` Invalid event ID · `404` Event not found

---

#### 6. Update Event
- **Endpoint:** `PATCH /api/v1/events/:id`
- **Access:** Protected (sudhu oi event er creator `organizer`)
- **Headers:** `Authorization: Bearer <JWT_TOKEN>` (or `Authorization: <JWT_TOKEN>`)
- **Updatable Fields:** `title`, `description`, `category`, `date`, `location`, `total_seats`, `price` *(kompokkhe ekta field dite hobe)*
- **Business Rules:**
  - Dynamic parameterized `SET` diye sudhu pathano fields + `updated_at = NOW()` update hoy.
  - `total_seats` update korle `available_seats = new_total_seats - sold` (`confirmed` bookings er `tickets_booked` sum). `available_seats < 0` hole `400` reject kore.
  - `price` update korle sudhu future bookings e effect pore; ager bookings er `total_price` change hoy na.
- **Request Body:**
```json
{
  "title": "TypeScript Masterclass",
  "total_seats": 60
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Event updated successfully",
  "data": {
    "id": 1,
    "title": "TypeScript Masterclass",
    "description": "Deep dive into enterprise TS patterns and modular design.",
    "category": "tech",
    "date": "2026-12-10T10:00:00.000Z",
    "location": "Dhaka Tech Hub",
    "total_seats": 60,
    "available_seats": 60,
    "price": "1500.00",
    "organizer_id": 1,
    "created_at": "2026-11-15T10:30:00.000Z",
    "updated_at": "2026-11-15T11:00:00.000Z"
  }
}
```
- **Error Cases:** `400` Validation failure / empty body / `total_seats` below sold tickets · `401` Unauthorized · `403` Not the event owner · `404` Event not found

---

#### 7. Delete Event
- **Endpoint:** `DELETE /api/v1/events/:id`
- **Access:** Protected (sudhu oi event er creator `organizer`)
- **Headers:** `Authorization: Bearer <JWT_TOKEN>` (or `Authorization: <JWT_TOKEN>`)
- **Business Rules:**
  - Event e kono `confirmed` booking thakle `400` diye delete block kora hoy.
  - Ta na hole event delete hoy (ar `cancelled` bookings `ON DELETE CASCADE` diye sathe delete hoye jay).
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Event deleted successfully",
  "data": null
}
```
- **Error Cases:** `400` Invalid ID / event has confirmed bookings · `401` Unauthorized · `403` Not the event owner · `404` Event not found

---

### Bookings Module

#### 8. Book Event Tickets
- **Endpoint:** `POST /api/v1/bookings`
- **Access:** Protected (`attendee` ba `organizer`, tobe nijer event book kora jabe na)
- **Headers:** `Authorization: Bearer <JWT_TOKEN>` (or `Authorization: <JWT_TOKEN>`)
- **Request Body:**
```json
{
  "event_id": 1,
  "tickets_booked": 2
}
```
- **Business Rules:**
  - Event na thakle `404`, organizer nijer event book korte gele `403`, event date par hoye gele ba `available_seats < tickets_booked` hole `400`.
  - Atomic transaction (`FOR UPDATE`) e `total_price = event.price * tickets_booked` calculate kore, `available_seats` komay, ar `status: "confirmed"` diye booking insert kore.
- **Success Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Tickets booked successfully",
  "data": {
    "id": 1,
    "event_id": 1,
    "attendee_id": 2,
    "tickets_booked": 2,
    "total_price": "3000.00",
    "status": "confirmed",
    "created_at": "2026-11-15T11:15:00.000Z",
    "updated_at": "2026-11-15T11:15:00.000Z"
  }
}
```
- **Error Cases:** `400` Validation failure / event already passed / insufficient seats · `401` Unauthorized · `403` Organizer booking own event · `404` Event not found

---

#### 9. Get User Bookings
- **Endpoint:** `GET /api/v1/bookings`
- **Access:** Protected (jekono authenticated user; sudhu `req.user.id` er nijer bookings newest first order e return kore)
- **Headers:** `Authorization: Bearer <JWT_TOKEN>` (or `Authorization: <JWT_TOKEN>`)
- **Success Response (`200 OK`):** (booking na thakle `data: []`)
```json
{
  "success": true,
  "message": "Bookings retrieved successfully",
  "data": [
    {
      "id": 1,
      "event": {
        "id": 1,
        "title": "TypeScript Masterclass",
        "date": "2026-12-10T10:00:00.000Z",
        "location": "Dhaka Tech Hub"
      },
      "tickets_booked": 2,
      "total_price": "3000.00",
      "status": "confirmed",
      "created_at": "2026-11-15T11:15:00.000Z"
    }
  ]
}
```
- **Error Cases:** `401` Missing or invalid token

---

#### 10. Cancel Booking
- **Endpoint:** `PATCH /api/v1/bookings/:id/cancel`
- **Access:** Protected (sudhu booking er owner)
- **Headers:** `Authorization: Bearer <JWT_TOKEN>` (or `Authorization: <JWT_TOKEN>`)
- **Business Rules:**
  - Prothome booking existence (`404`) ar ownership (`403`) check kore.
  - Already `cancelled` hole `409`, ar event date par hoye gele `400` return kore.
  - Transaction er moddhe booking `status` `"cancelled"` kore ar `tickets_booked` abar `events.available_seats` e jog kore dey.
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Booking cancelled successfully",
  "data": {
    "id": 1,
    "event_id": 1,
    "attendee_id": 2,
    "tickets_booked": 2,
    "total_price": "3000.00",
    "status": "cancelled",
    "created_at": "2026-11-15T11:15:00.000Z",
    "updated_at": "2026-11-15T12:00:00.000Z"
  }
}
```
- **Error Cases:** `400` Invalid booking ID / event already passed · `401` Unauthorized · `403` Not the booking owner · `404` Booking not found · `409` Booking is already cancelled

---

## Folder Structure

```text
B4-A2-Eventhive/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── package.json
├── package-lock.json
├── tsconfig.json
├── vercel.json
└── src/
    ├── app.ts
    ├── server.ts
    ├── config/
    │   ├── db.ts
    │   └── env.ts
    ├── middleware/
    │   ├── auth.middleware.ts
    │   └── error.middleware.ts
    ├── modules/
    │   ├── auth/
    │   │   ├── auth.controller.ts
    │   │   ├── auth.route.ts
    │   │   ├── auth.service.ts
    │   │   └── auth.validation.ts
    │   ├── event/
    │   │   ├── event.controller.ts
    │   │   ├── event.route.ts
    │   │   ├── event.service.ts
    │   │   └── event.validation.ts
    │   └── booking/
    │       ├── booking.controller.ts
    │       ├── booking.route.ts
    │       ├── booking.service.ts
    │       └── booking.validation.ts
    ├── types/
    │   └── express.d.ts
    └── utils/
        └── appError.ts
```
