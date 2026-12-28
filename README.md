# Event Management System

A full-stack prototype for creating events, discovering listings, and booking tiered tickets. Built with a React client, an Express REST API, and a relational MySQL database.

## Features

- User registration and login using JWT authentication and bcrypt password hashing.
- Event creation, browsing, updating, and deletion.
- Ticket categories and tiered pricing (General, VIP, Premium).
- Checkout flow with Razorpay integration for development/testing; no live payment processing is claimed.
- React/Vite frontend with navigation and API integration.

## Architecture

```mermaid
flowchart LR
  U[User] --> C[React / Vite]
  C -->|HTTP requests| A[Express / Node.js]
  A --> D[(MySQL)]
  A -. Checkout flow .-> P[Razorpay test environment]
```

| Layer | Technology |
| --- | --- |
| Client | React, Vite, React Router, Axios |
| API | Node.js, Express |
| Data | MySQL, mysql2 |
| Authentication | JWT, bcryptjs |
| Checkout | Razorpay development integration |

## Run locally

Prerequisites: Node.js and npm, a running MySQL instance, and development credentials for any checkout functionality you plan to test.

```bash
git clone https://github.com/Sukrant1/Event_Management_System.git
cd Event_Management_System
cd server
npm install
```

Configure the server's local `.env` with the database connection, JWT secret, port, and applicable Razorpay test credentials. Inspect the server configuration for exact variable names. Never commit your `.env` or real credentials.

Start the API:

```bash
npm run dev
```

In a second terminal, from the repository root:

```bash
cd client
npm install
npm run dev
```

Open the development URL printed by Vite (typically http://localhost:5173).

## Repository layout

- `client/`: React frontend and UI.
- `server/`: Express backend, authentication, data access, and event/checkout logic.

## Suggested smoke test

1. Register a test user and log in.
2. Create an event with multiple ticket tiers.
3. Browse the event listing and attempt a booking.
4. Verify invalid inputs and unauthenticated requests are handled appropriately.
5. Use test credentials only for checkout. Do not submit a real payment.

## Project status

This is a learning/portfolio prototype. Production hosting, end-to-end test coverage, and live payment processing are not claimed. Next improvements: reproducible database initialization, API regression tests, and a documented deployment path.
